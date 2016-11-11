# Keyword
1. Single point of Failure
2. Most Critical Element
3. Complexity
4. Reliability

# Reliability
## Correctness
  - result
  - uptime
- Error
  - module/algorithm defect
  - environmental problem
    - mem leak
    - network

# Error handling strategy, 3 main approaches
  - Ignore error
  - Fail fast
  - Degrade gracefully

## Ignore error
- assume errors will not happen
- Pros: maximizing uptime
- Cons: wrong output (minimize correctness)

## Fail fast
- immediately terminate execution. 
- maximize correctness
- minimizes uptime

## Degrade gracefully 
- detects errors, handles the error and continues execution as appropriate
-  maximizes the reliability, both 
  - correctness 
  - uptime. 
- requires much more thought and effort to implement
- Eg: 
  - TCP/IP: error: dropped packets -> return error
  - Client/server: retry