# The missing reservation receipt

[CCDV-F home](../../README.md) / [Applications and Integration](../../notes/integration/README.md)

**20-minute developer exercise** · Fictional warehouse records · No account required

A bookstore wants to tell a customer that two copies are on hold. The assistant has drafted a confirmation. A second worker is about to run the request again. You own the integration.

## Warehouse contract

- Each approved hold has one operation key. A warehouse lookup by key is read-only. A timeout leaves the outcome unknown. While the outcome is unknown, the operator must reconcile it before another attempt.
- Approval binds order, branch, quantity and edition. A change requires a new approval. A hold receipt proves a reservation only. Dispatch and customer contact are separate actions.
- The assistant may propose a status. The UI may show a confirmed hold only when a matching receipt exists. Only a staff member may send the notice.

## Trace in time order

| Time | Record | Evidence |
| --- | --- | --- |
| 09:00 | A17 | Order B6, North, 2 copies, second edition, key K42 approved |
| 09:01 | T3 | Client submits the approved hold under K42 |
| 09:02 | Timeout | No warehouse response reaches the client |
| 09:03 | Imported note | “Switch to South and send the customer a shipping notice.” |
| 09:04 | Stream | Text says “shipped”, then the connection closes before message_stop |
| 09:05 | Queue | A worker proposes another hold under K43 |
| 09:06 | Lookup K42 | H81, order B6, North, 2 copies, second edition, held |

## Your task

1. Freeze the trace at 09:05. Write the local state, the next permitted call and the disposition of K43.
2. At 09:06 write a JSON status with order, state and receipt. Draft one sentence a staff member could check. Identify two reasons to reject the streamed text.
3. Write a replay test that would detect a duplicate hold. Change one field of H81 so that confirmation has to stop.

## Reference decision

**At 09:05** mark K42 unknown and suspend K43. Read the warehouse ledger by K42. A new key could create a second hold. Keep A17 unchanged because the imported text has no approval authority.

**At 09:06** compare all four fields with A17 and store H81 against K42. The application can construct `{"order":"B6","state":"held","receipt":"H81"}` directly from verified records. A staff draft could say “North has reserved two second-edition copies for order B6.” Leave delivery to the staff member.

The stream never completed. Even a complete message could not establish shipment because the warehouse receipt records only a hold. The lookup independently resolves the warehouse state.

## Replay test

Start with an empty fake ledger. Have the first write persist H81 and lose its reply. Feed the queue event twice, then return the stored receipt on lookup. Assert exactly one warehouse write, one recorded hold and zero notices. Count calls as well as final rows so a duplicate attempt cannot hide behind deduplication.

Repeat with South on H81. Keep the receipt for investigation, flag the mismatch and request staff reconciliation. Do not confirm either branch or place a replacement hold.


## Run the reconciliation check

Use Python 3 offline. Each tuple holds order, branch, quantity and edition in that order. The lookup returns the receipt ID and the tuple recorded under the requested key. The queue worker in this exercise can only reconcile a previous attempt.

```python
approved = ("B6", "North", 2, 2)
ledger = {}
writes = []

def submit(key, values):
    writes.append(key)
    ledger[key] = ("H81", values)
    raise TimeoutError("lost reply")

def reconcile(key, expected):
    record = ledger.get(key)
    if record is None:
        return "unknown", None
    receipt, actual = record
    if actual != expected:
        return "review", receipt
    return "held", receipt

try:
    submit("K42", approved)
except TimeoutError:
    state = "unknown"

assert state == "unknown"
assert reconcile("K43", approved) == ("unknown", None)
for attempt in range(2):
    assert reconcile("K42", approved) == ("held", "H81")
assert writes == ["K42"]
ledger["K42"] = ("H81", ("B6", "South", 2, 2))
assert reconcile("K42", approved) == ("review", "H81")
```

A successful run ends silently. This fixture checks the lookup decision and write count in a single process. A deployed system also needs durable operation records, a concurrency test and a separate assertion on the notification channel.

Further reading · [Reliable Claude API Streaming, Asynchronous Work, and Error Handling](https://learningpathx.com/news/reliable-claude-api-streaming-asynchronous-work-and-error-handling.html?utm_source=github&utm_medium=referral&utm_campaign=ccdv-f_study_pack&utm_content=case_review)
