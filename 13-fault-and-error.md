# Fault and Error

Every system fails sometimes. Faults fall into three categories: hardware, software, and human. Knowing which kind you're dealing with tells you how to prevent it and how to recover.

## 1. What is a Fault?

Any time the system isn't responding the way it should, there is a fault or error somewhere. Every component we've studied (servers, databases, message queues, caches, load balancers) can fail, and the more components, the more complex the failure possibilities.

## 2. The Three Categories

| Category | Cause | Nature |
| --- | --- | --- |
| Hardware | Physical and infrastructure failures | Random, unpredictable |
| Software | Code, configuration, and deployment problems | Not random, deterministic |
| Human | Mistakes by people in the development cycle | Unpredictable |

## 3. Hardware Faults

Problems with the physical machines and infrastructure: servers, databases, message queues, network, power.

Common causes:

- Disk is full
- Out of memory
- Server is down
- Damaged network cables
- Power supply problems
- Overheating
- A node being misconfigured or hit by a sudden spike in requests
- A compromised or crashed database

Characteristics:

- Random: it can happen at any time.
- Abrupt: hardware usually fails suddenly, with little warning.
- Largely inevitable: we have limited control. We can set alerts when we sense risk, but we can't prevent every failure.

How we handle it:

- Use multiple servers and multiple databases (redundancy), so if one fails, the others keep the system running.
- Scale the system so it can absorb failures.

## 4. Software Faults

Problems in the code, configuration, or deployment.

Common causes:

- Badly written code
- Unhandled exceptions
- Edge cases that were missed in testing and only appear when real users use the app
- Configuration errors in microservices or APIs
- Deployment issues: something works in development but not in production (or vice versa) because the environments don't match
- Merge conflicts: two developers change the same feature or file in parallel, and the combined code breaks something
- Performance problems: requests taking too long

Characteristics:

- Not random: there is always a cause somewhere in the code or configuration, and it can be found.
- Deterministic: following the same steps reproduces the same error every time. This makes it easier to debug.
- But if left unfixed, it can break the system and ruin the user experience, so fix it carefully and quickly.

How we prevent it:

- Write clean code and handle exceptions properly
- Consider edge cases
- Test thoroughly on every build
- Configure environment variables carefully
- Set up the same configurations (databases, APIs) in the development environment so you can replicate and fix issues

## 5. Human Faults

Mistakes made by people involved in the software development cycle. Not exactly a "fault" in the machine sense, but considered the most important category.

Why it matters:

- Humans are unpredictable. Unlike hardware or software, which often give alerts before failing, a human mistake may come with no warning.
- Yet humans are also the most powerful component: nothing works without them.
- Even AI-generated code needs human review, because someone must be accountable for what's built and used by other people.

How we reduce it:

- Avoid band-aid or quick fixes done the wrong way
- Go deep into the system and fix the root cause across every affected area
- Take responsibility for the code you ship

## 6. Side-by-Side Comparison

| | Hardware | Software | Human |
| --- | --- | --- | --- |
| Examples | Disk full, server down, power cut, overheating | Bugs, bad config, edge cases, merge conflicts, env mismatch | Quick fixes, careless changes, missed reviews |
| Predictable? | No, random and abrupt | Yes, deterministic and reproducible | No, unpredictable |
| Warning before failure? | Sometimes (alerts) | Often visible in logs and tests | Rarely |
| Control we have | Low | High | Moderate |
| Main defense | Redundancy (multiple servers and databases) and scaling | Good code, testing, configuration | Discipline, code review, fixing root causes |

## 7. Key Takeaways

- A fault means the system isn't behaving as expected.
- There are three types: hardware, software, and human.
- Hardware failures are random and inevitable, so use redundancy and scaling.
- Software failures are deterministic, so you can find, reproduce, and fix them. Test well and configure environments carefully.
- Human errors are unpredictable but also the most important, so fix problems at the root, not with quick patches.

The transcript ends as the speak
