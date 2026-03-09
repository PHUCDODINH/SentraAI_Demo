# SentraAI

**Catch broken agents before they reach production.**

SentraAI is a CI/CD reliability platform for AI agents. Define expected behaviors, run tests on every deploy, and know instantly when a prompt or model change breaks something.

---

## The Problem

When you change a prompt, swap a model, or modify a tool — you have no reliable way to know if you just broke your agent.

Your current options:
- ❌ Manually test it yourself — slow and inconsistent
- ❌ Deploy and hope — dangerous for any production system
- ❌ Write custom eval scripts — time-consuming, no standard

SentraAI fixes this by bringing automated regression testing to AI agent development.

---

## How It Works

**1. Instrument your agent**
```python
import sentraai

sentraai.init("YOUR_API_KEY")

@sentraai.agent
def research_agent(task: str):
    # your agent code
    ...
```

**2. Define test scenarios**
```yaml
# sentraai.yaml
tests:
  - name: healthcare_startup_research
    input: "Find 5 AI startups in healthcare"
    conditions:
      - output contains at least 5 company names
      - no tool errors occurred
      - runtime < 30 seconds
```

**3. Run in CI**
```bash
sentraai test
```

```
Running agent tests...

✓ healthcare_startup_research     (passed, 24s)
✗ competitor_analysis             (failed — only 2 results returned)
✓ market_size_estimation          (passed, 18s)

2 passed · 1 failed
```

**4. Block broken deploys**
```yaml
# .github/workflows/agent-ci.yml
name: Agent CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Agent Tests
        uses: sentraai/action@v1
        with:
          api_key: ${{ secrets.SENTRAAI_KEY }}
```

---

## Features

- **Agent test runner** — define pass/fail behavioral conditions for any agent
- **GitHub Actions integration** — block merges when agent tests fail
- **Framework agnostic** — works with LangChain, CrewAI, AutoGen, LlamaIndex, or custom agents
- **Run history** — full execution logs and pass/fail tracking per agent
- **Failure diagnostics** — see exactly which condition failed and why
- **Usage dashboard** — track test executions, failure rates, and trends across agents

---

## Installation

```bash
pip install sentraai
```

Requires Python 3.8+

---

## Quickstart

```python
import sentraai

# Initialize with your API key
sentraai.init("YOUR_API_KEY")

# Wrap your agent
@sentraai.agent
def my_agent(task: str) -> str:
    # your existing agent code
    return result

# Or use the context manager
with sentraai.trace("my_agent"):
    result = run_my_agent(task)
```

Define your first test in `sentraai.yaml` and run:

```bash
sentraai test
```

---

## Pricing

| Plan | Price | Executions | Overage |
|---|---|---|---|
| Free | $0/mo | 100 / mo | Hard cap |
| Pro | $49/mo | 2,000 / mo | $0.03 per extra |
| Team | $199/mo | 20,000 / mo | $0.02 per extra |

A **billable execution** is any scenario that successfully reaches your agent, regardless of pass or fail outcome. Configuration errors and sub-2-second failures are never counted.

---

## Supported Frameworks

| Framework | Status |
|---|---|
| LangChain | ✅ Supported |
| CrewAI | ✅ Supported |
| AutoGen | ✅ Supported |
| LlamaIndex | ✅ Supported |
| Custom Python agents | ✅ Supported |

---

## Status

SentraAI is currently in pre-launch development.

⭐ Star this repo to follow progress
📬 Join the waitlist at [sentraai.com](https://sentraai.com)

---

## Why SentraAI

The same way every software team today takes unit tests and CI pipelines for granted, every AI agent team will eventually require the same reliability infrastructure.

SentraAI is building that infrastructure now — before broken agents become your users' problem.

---

## License

MIT
