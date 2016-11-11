# Purpose
- Easy to scale
- Asynchronous
- Loosely coupling

# Citizens
1. Message Types
- Immutable
2. Queues: 
- Reliable, HA
3. Worker Types
- Simple
- Scalable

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
