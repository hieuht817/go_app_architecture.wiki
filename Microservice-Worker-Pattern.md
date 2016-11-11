*status: draft
# Purpose
- Easy to scale
- Asynchronous
- Loosely coupling

# Citizens
1. Message Types
- Immutable
- Message Type & corresponding worker should be backward compatible
- The action should be Idempotent
2. Queues: 
- Reliable, HA (best effort)
- Worker Failure Handling: Dead Letter Queue
3. Worker Types
- Stateless
- Scalable
- Continuously Deliverable

## Constraints
- 1 Queues - 1 Worker Type
- 1-way communication
- Immutable message

# How
## Universal Flow
1. Message --appended to--> Queue
2. Queue --deliver Message--> Worker
  a. Best effort
  b. Retry if fail
3. Worker does the job
  a. May more loop Message --appended to--> Queue

# Status tracking
1. Logging
2. States
