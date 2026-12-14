# Phase 16 — SMS Ingestion

**Duration:** 6 evenings · **Week 17–18** · **9 steps**

The original hard problem, attempted only now that everything under it is solid. Your phone forwards bKash and Nagad messages, and they become transactions.

**Done when:** A forwarded bKash SMS becomes a transaction automatically, the same message sent five times creates exactly one, and a message you cannot parse waits safely in a review queue.

**Implements:** FR-8.1 – FR-8.5

**Tools introduced:** idempotency keys, content hashing, versioned regex templates, golden fixtures

---

## 16.1 Store raw messages, forever

**Why:** Parsing is a guess that improves over time. The message itself is the fact. Keep the fact.

**Learn this:** This is the most valuable architectural idea in the whole project — keep the raw input, derive everything else, and make the derivation repeatable. Improve a parser and you can re-derive the past.

**File:** `apps/api/migrations/010_raw_message.ts`

```ts
await db.schema
  .createTable("raw_message")
  .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
  .addColumn("user_id", "uuid", (c) => c.notNull().references("users.id").onDelete("cascade"))
  .addColumn("source", "text", (c) => c.notNull().defaultTo("sms"))
  .addColumn("sender", "text", (c) => c.notNull())
  .addColumn("body", "text", (c) => c.notNull()) // verbatim, never edited
  .addColumn("received_at", "timestamptz", (c) => c.notNull())
  .addColumn("content_hash", "text", (c) => c.notNull())
  .addColumn("status", "text", (c) => c.notNull().defaultTo("pending"))
  .addUniqueConstraint("raw_message_hash_uq", ["user_id", "content_hash"])
  .execute();

// source: sms | telegram | csv | manual
// status: pending | parsed | unparsed | ignored
```

`parser_template` gets the same `source` column in step 16.4, so a Telegram message is
parsed by Telegram templates instead of being tried against bKash regexes.

> **Seam S3 — inbound messages have a source.** See `docs/SEAMS.md`. One column. Without
> it, `raw_message` silently means "SMS", and a Telegram bot (backlog B3) or a CSV
> import (B4) would need its own table, its own dedupe, its own review queue and its own
> reprocess path — a second copy of a pipeline you already built and tested. With it,
> every inbound channel shares one pipeline and adding a channel means adding templates.

**Check it works:** Inserting the same sender + body + minute twice violates the unique constraint

---

## 16.2 Issue device tokens

**Why:** Your phone needs to authenticate without holding your password, and you need to be able to revoke it if the phone is lost.

**Learn this:** Store a hash of the token, never the token itself — same reasoning as passwords. Show the real value once, at creation, and never again.

**File:** `apps/api/src/services/deviceService.ts`

```ts
async function issue(userId: string, label: string) {
  const token = randomBytes(32).toString("base64url");

  await db
    .insertInto("device_token")
    .values({
      user_id: userId,
      label,
      token_hash: createHash("sha256").update(token).digest("hex"),
    })
    .execute();

  return token; // shown once, never retrievable again
}
```

**Check it works:** A revoked token gets 401 on the very next ingest attempt

---

## 16.3 Build an ingest endpoint that cannot double-count

**Why:** Your phone will retry. The network will duplicate. You will reprocess. None of those may create a second transaction.

**Learn this:** Three independent defences, because this is money — a content hash on the message, an idempotency key on the request, and a unique index on `transaction.source_message_id`. Any one would usually be enough; together they make double-counting effectively impossible.

**File:** `apps/api/src/http/routes/ingest.ts`

```ts
ingestRoutes.post("/", requireDevice, async (req, res) => {
  const results = [];

  for (const m of req.body.messages) {
    const hash = sha256(`${m.sender}|${m.body}|${minuteOf(m.receivedAt)}`);

    // store first, parse second: a parser bug must never lose the message
    const inserted = await db
      .insertInto("raw_message")
      .values({
        user_id: req.userId,
        sender: m.sender,
        body: m.body,
        received_at: m.receivedAt,
        content_hash: hash,
      })
      .onConflict((oc) => oc.columns(["user_id", "content_hash"]).doNothing())
      .returning("id")
      .executeTakeFirst();

    if (inserted) results.push(await parseAndPost(req.userId, inserted.id));
  }

  res.json({ data: summarise(results) }); // always 200, duplicates are normal
});
```

**Check it works:** Send the same batch five times — one transaction exists, and the response reports the duplicates as skipped

---

## 16.4 Make parser templates data, not code

**Why:** bKash will change their wording. If templates are code, that means a deploy. If they are rows, it is an edit.

**Learn this:** Every parse records which template version produced it. When a result looks wrong you can see exactly which rule made it — the difference between a fixable system and a mysterious one.

**File:** `apps/api/migrations/011_parser_template.ts`

```ts
await db.schema
  .createTable("parser_template")
  .addColumn("id", "uuid", (c) => c.primaryKey().defaultTo(sql`gen_random_uuid()`))
  .addColumn("provider", "text", (c) => c.notNull()) // bkash | nagad | dbbl
  .addColumn("version", "integer", (c) => c.notNull())
  .addColumn("sender_pattern", "text", (c) => c.notNull())
  .addColumn("body_regex", "text", (c) => c.notNull())
  .addColumn("field_map", "jsonb", (c) => c.notNull())
  .addColumn("txn_kind", "text", (c) => c.notNull())
  .addColumn("is_active", "boolean", (c) => c.notNull().defaultTo(true))
  .execute();
```

A row, in practice:

```
provider: "bkash", version: 3
body_regex:
  You have received Tk (?<amount>[\d,]+\.\d{2}) from (?<from>\d+)\.
  Fee Tk (?<fee>[\d.]+)\. Balance Tk (?<balance>[\d,]+\.\d{2})\.
  TrxID (?<txnId>\w+)
```

**Check it works:** Adding a template row changes parsing behaviour with no code change and no deploy

---

## 16.5 Build a golden fixture test suite

**Why:** A regex that fixes today's message while quietly breaking last month's is the easiest mistake to make here.

**Learn this:** A golden test is an input file plus its expected output. Every new template must keep every existing fixture passing. This turns parser work from guessing into engineering.

**File:** `apps/api/tests/fixtures/bkash/received-with-fee.txt`

```
You have received Tk 1,500.00 from 01712345678.
Fee Tk 0.00. Balance Tk 4,231.50. TrxID 9FG4H2KL9 at 12/03/2026 14:22
```

**File:** `apps/api/tests/fixtures/bkash/received-with-fee.expected.json`

```json
{
  "provider": "bkash",
  "templateVersion": 3,
  "direction": "in",
  "amountMinor": 150000,
  "feeMinor": 0,
  "balanceMinor": 423150,
  "counterparty": "01712345678",
  "txnId": "9FG4H2KL9"
}
```

**File:** `apps/api/tests/parser.test.ts`

```ts
for (const fixture of loadFixtures()) {
  it(`parses ${fixture.name}`, async () => {
    const result = await parse(fixture.sender, fixture.body);
    expect(result).toEqual(fixture.expected);
  });
}
```

**Check it works:** Change one template and any fixture it breaks fails by name

---

## 16.6 Build the review queue

**Why:** A message you cannot parse must never be dropped silently. Silence is how you lose trust in your own data.

**Learn this:** Failure is a state, not an error. An unparsed message sits in a queue; you classify it by hand; that classification becomes a proposed new template. The system gets better because it failed visibly.

**File:** `apps/api/src/http/routes/review.ts`

```ts
reviewRoutes.get("/", async (req, res) => {
  res.json({ data: await rawMessageRepo.unparsed(req.userId) });
});

reviewRoutes.post("/:id/resolve", async (req, res) => {
  // the user says what it meant: amount, direction, account, category
  // -> post the transaction, mark the message parsed,
  //    and store a suggested template for you to review
  res.json({ data: await reviewService.resolve(req.userId, req.params.id, req.body) });
});
```

**Check it works:** Forward a message from an unknown sender — it appears in the review list instead of vanishing

---

## 16.7 Make reprocessing safe

**Why:** You fix a template. Every message it should have parsed is still sitting there. Replay them.

**Learn this:** This only works because of the unique index on `transaction.source_message_id`. Reprocess as often as you like — an already-posted message can never post twice.

**File:** `apps/api/src/services/reprocessService.ts`

```ts
export async function reprocess(userId: string) {
  const pending = await rawMessageRepo.unparsed(userId);
  let reparsed = 0;

  for (const msg of pending) {
    const parsed = await parse(msg.sender, msg.body);
    if (!parsed) continue;

    // UNIQUE(source_message_id) makes this idempotent
    await transactionService.createFromMessage(userId, msg.id, parsed);
    reparsed++;
  }

  return { reparsed, stillFailing: pending.length - reparsed };
}
```

**Check it works:** Run it twice in a row — the second run reports zero reparsed and creates nothing

---

## 16.8 Set up the phone forwarder

**Why:** The last piece, and the least glamorous. No code needed on the phone.

**Learn this:** Reading SMS is restricted on the Play Store, so this is a personal-device setup, not something you could ship. That is exactly why manual entry was built first and stays the foundation.

**Where:** MacroDroid or Tasker, on Android

```
Trigger:  SMS Received, from  bKash | NAGAD | your bank's sender id

Action:   HTTP POST
  URL:     https://api.yourdomain.com/ingest
  Headers: Authorization: Device <your device token>
           Idempotency-Key: [sms_id]
  Body:    {
             "messages": [{
               "sender": "[sms_sender]",
               "body": "[sms_message]",
               "receivedAt": "[timestamp]"
             }]
           }

iOS: not possible. Apple gives no app access to SMS. Manual entry only.
```

**Check it works:** Spend ৳10 on bKash and watch the transaction appear in your app within seconds

---

## 16.9 Add a second provider and prove versioning works

**Why:** One provider might be luck. Two proves the design holds.

**Learn this:** When bKash changes a message format, you add version 4 and leave version 3 active. Old messages still parse with the old rule; new ones match the new one. Nothing is rewritten, nothing is lost.

```
Order to add providers:

1. bKash      most of your transactions, well-structured messages
2. Nagad      similar shape, different wording
3. your bank  card and ATM messages, often the messiest
4. Rocket / others, only if you use them

For each: collect 10 real messages, write fixtures FIRST,
then write the template until every fixture passes.
```

**Check it works:** Both providers parse correctly, and a deliberately outdated message still parses via its older template version
