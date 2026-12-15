# Interview Preparation — `computer-use-agent-benchmark`

- **Category:** Computer Use and Browser Automation
- **Target Role:** Computer Use Specialist
- **Architecture:** Trajectory state-machine verification and single-use human-approval gates.
- **Key Design Decision:** Consuming approval tokens per consequential action so one approval cannot authorize subsequent actions.
- **Testing & Quality:** Automated unit/integration tests run offline without paid API keys (`2/2` passing).
- **Limitations:** Baseline deterministic heuristics are designed for reproducible benchmarking and should be paired with human expert review in production.
- **Common Interview Question:** *How would you extend `computer-use-agent-benchmark` for production scale?* Add persistent storage (PostgreSQL), async worker queues, configurable rubric weights, and human-in-the-loop audit logs.
