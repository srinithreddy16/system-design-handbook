# Pub-Sub Model

Publishers, subscribers, and what a message queue must handle: ordering, poison messages, dead letter queues, and duplicates. Plus when to use (and avoid) message queues.

## 1. What is Pub-Sub?

Pub-Sub = Publisher-Subscriber. It is simply the message queue idea, with multiple publishers and multiple subscribers.

```
Publisher 1 ──┐                      ┌──> Subscriber 1  (push)
Publisher 2 ──┼──> Message Queue ────┼──> Subscriber 2  (pull)
Publisher 3 ──┘                      └──> Subscriber 3
```

- Publishers send messages to the queue.
- Subscribers receive them. Some may use push, others pull.

## 2. What the Message Queue Does in Pub-Sub

| Responsibility | What it means |
| --- | --- |
| Hold requests | Stores messages until they can be delivered |
| Deliver them | Sends messages one by one to subscribers |
| Handle failures | Moves failed messages to a DLQ (see below) |
| Check subscriber health | Knows which subscribers are alive and working well |
| Reroute | If a subscriber is down, sends the message to another one |
| Track performance | Sends priority tasks to the subscriber that's working most efficiently |

## 3. Factors That Affect Pub-Sub

### 3.1 Message Order

Since messages are async, the order usually doesn't matter. But if you need some order:

- Use a priority queue, or
- Handle the order in your application, or
- Add order information inside the message itself

### 3.2 How Messages Are Consumed

There is no guaranteed order in which subscribers pick messages. A consumer may pick message #100 before message #1, based on priority or just randomly.

### 3.3 Poison Messages

A poison message is one that can't be processed, for example because it's invalid or bad data, or because it keeps failing even after many attempts.

Retrying it forever wastes the consumer's time and resources and achieves nothing, which is why it's called "poison."

### 3.4 Dead Letter Queue (DLQ)

The solution to poison messages.

```
Producer ──> Message Queue ──> Consumer
                  │
         (message fails)
                  ▼
           Dead Letter Queue (DLQ)
```

- The main queue doesn't stop. It moves on to the next message.
- The failed message goes to a separate queue, the DLQ, so it can be retried later or investigated.
- The team can then check logs of failed messages, or send the publisher a report: how many messages passed, how many failed, and why.

DLQ = Dead Letter Queue.

### 3.5 Duplicate Messages

A message that has already been processed by Subscriber 1 must not be processed again by Subscriber 2. This matters when a message carries something that can't be done twice (like a payment).

The queue prevents this by:

- Deleting the message once it's processed
- Optionally keeping a record of which producer sent it and which subscriber handled it

## 4. When to Use a Message Queue

| Use case | Why it fits |
| --- | --- |
| Async operations | No need to wait for a response |
| Decoupling / analytics and logging | Capture where users land, why orders fail, logs, and so on without slowing the main app |
| Load balancing | The queue holds requests and hands them to servers one at a time |
| Deferred / scheduled work | Daily reports, or products added all day that go live in the evening |

## 5. When NOT to Use a Message Queue

| Situation | Why to avoid |
| --- | --- |
| Low request volume | Message queues are a costly service. For a few requests, call the other service directly (for example, send emails straight to the email service). |
| Real-time applications | You need an immediate response, but a queue adds delay. |
| You need an acknowledgement | The sender is waiting for a reply, which a queue normally doesn't provide. |

## 6. Quick Summary

| Term | Meaning |
| --- | --- |
| Pub-Sub | Many publishers and many subscribers connected through a message queue |
| Poison message | A message that can't be processed and keeps failing |
| DLQ | A separate queue holding failed messages |
| Duplicate handling | Delete processed messages so they aren't processed twice |
| Message order | Not guaranteed. Use priority or add order info if needed |

### Key Takeaways

- Pub-Sub is the message queue model, with publishers on one side and subscribers on the other.
- The queue holds, delivers, retries, checks subscriber health, and avoids duplicates.
- Poison messages are moved to a DLQ so they don't block everything.
- Use queues for async, decoupled, deferred, and load-balancing work.
- Avoid them for low traffic, real-time responses, or when you need acknowledgements.

This completes the message queue section.
