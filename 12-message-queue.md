# Message Queue

Sync vs async requests, what a message queue is, and the different ways a queue can deliver messages.

## 1. Two Types of Requests

| | Synchronous (Sync) | Asynchronous (Async) |
| --- | --- | --- |
| Response | Must be returned immediately | No hurry, or no response needed at all |
| System behavior | Waits and focuses on the request | Takes the request, then does the work in the background |
| Rule of thumb | "I need the answer now to continue." | "Fire and forget." |

## 2. Example: Placing an Order on an E-commerce Site

When someone buys a product, three things must happen:

| Task | Sync or Async? | Why |
| --- | --- | --- |
| Update inventory | Sync | If one item is left, it must be marked out of stock immediately, otherwise another buyer may order it. |
| Send confirmation email | Async | Going out a minute late is fine. A third-party email service can handle it. |
| Notify delivery partner | Async | Not urgent, and our system doesn't need to manage delivery. Pass it to a delivery service and move on. |

This is how a distributed system works: many separate services (email, SMS, WhatsApp, delivery) communicate to fulfill one requirement, and our system doesn't stop to wait for each.

## 3. When to Use Sync vs Async

**Use Sync when:**

- Financial or security-sensitive operations. Responses must be immediate.
- Tasks have dependencies. Example: you can't send an order email before the order is processed and confirmed.

**Use Async when:**

- You can fire the request and forget about it.
- This speeds up the system and frees it to do other work.

Common async examples:

- Broadcasting: email, SMS, WhatsApp notifications, live match updates (latency can range from 0 to 10 seconds depending on network)
- OTP messages: the OTP timer is usually 30+ seconds because the message is handled asynchronously

## 4. What is a Message Queue?

A message queue is a buffer (or broker) that sits between two services and holds requests until the receiving service is ready.

```
E-commerce App ──> [ Message Queue ] ──> Email Service
   (Producer)        (holds requests)       (Consumer)
```

The app simply dumps its email requests into the queue, and the queue takes care of delivering them.

### Key terms

| Term | Also called | Role |
| --- | --- | --- |
| Producer | Publisher | Puts messages into the queue |
| Consumer | Subscriber | Takes messages out of the queue |
| Message queue | Broker | Holds and delivers messages |

## 5. Why Not Call the Email Service Directly?

You can, but then:

- Our system stays busy with every call.
- If the email service is down, our app must handle the failure itself.

With a message queue:

- Our app sends the request and is done.
- The queue holds the requests.
- The queue handles failed calls and retries.
- The queue controls the load sent to the third-party service.

## 6. Ways a Queue Delivers Messages

### FIFO (First In, First Out)

Messages are delivered in the order they arrived: first message first, then second, then third.

FIFO has two styles:

**a) Strict order**

If message 3 fails, the queue stops. Message 4 can't be processed until 3 is handled.
Not recommended: one failure blocks everything.

**b) Unordered queue**

If message 3 fails, the consumer skips ahead and continues with message 4.
The system keeps running even when individual messages fail.

### Priority Queue

Messages are not served in arrival order. Each message gets a priority number, and higher-priority messages are picked first.

| Message | Priority (1 = most important) | Order picked |
| --- | --- | --- |
| Message 4 | 1 | 1st |
| Message 2 | 3 | 2nd |
| Message 3 | 8 | 3rd |
| Message 1 | 10 | 4th |

In this example, a lower number means higher priority. You can reverse this convention if you want.

## 7. Pull vs Push Delivery

| | Pull-based | Push-based |
| --- | --- | --- |
| Who starts the communication? | The consumer | The queue |
| How it works | Consumer asks for a message when it's free | Queue sends messages to the consumer as they arrive |
| Good for | Consumers that work at their own pace | Getting messages to consumers immediately |

```
PULL:   Consumer ──"give me the next message"──> Queue

PUSH:   Queue ──"here's a message"──> Consumer
```

## 8. Quick Summary

| Concept | Meaning |
| --- | --- |
| Sync request | Needs an immediate response |
| Async request | Fire and forget, with no waiting |
| Message queue | Buffer/broker between services |
| Producer / Publisher | Sends messages into the queue |
| Consumer / Subscriber | Receives messages from the queue |
| FIFO | Oldest message goes first |
| Strict order | Stops if one message fails (not recommended) |
| Unordered | Skips failures and keeps going |
| Priority queue | Important messages go first |
| Pull | Consumer requests messages |
| Push | Queue sends messages |

### Key Takeaways

- Sync is for urgent, dependent, or security-critical work. Async is for work that can happen later.
- A message queue lets services communicate without waiting on each other.
- It also stores requests, handles failures, and controls load.
- Choose the delivery style (FIFO, unordered, priority, pull, push) based on what your system needs.

The transcript ends mid-sentence as the next topic begins. The speaker's earlier promise to cover failed requests in more detail ("what happens to the third request") is not answered in this section, so it will likely come later.
