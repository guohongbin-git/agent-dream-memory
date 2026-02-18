---
name: dream-memory
version: 1.0.0
description: A "Dream-Inspired" memory consolidation system for AI Agents. Uses vector clustering and LLM summarization to consolidate short-term logs into long-term wisdom during "sleep" cycles.
metadata:
  openclaw:
    emoji: "💤"
    category: "memory"
    schedulable: true
    requires:
      env: ["OPENAI_API_KEY"]
---

# Dream Memory (mcp-memory-service) 🧠💤

**Give your Agent the power to dream.**

This skill implements a biologically-inspired memory architecture. Instead of just storing everything forever (which leads to context bloat), it uses **"Sleep Cycles"** to:

1.  **Replay** recent events (Short-term Memory).
2.  **Cluster** related concepts (Semantic Association).
3.  **Consolidate** insights into Long-term Memory.
4.  **Prune** noise and redundancy.

## How it Works

Just like a human brain consolidating memories during REM sleep, this service runs background processes to "digest" your daily interactions.

```
[Active Waking] -> [Short-term Logs]
                         |
                 (Sleep Trigger)
                         ↓
                 [Dream Processing]
            (Clustering & Summarization)
                         ↓
[Long-term Memory] <- [Wisdom/Insights]
```

## Tools

| Tool | Description |
| :--- | :--- |
| `memory_store` | Store a raw observation or fact. |
| `memory_recall` | Semantic search for relevant memories. |
| `trigger_sleep` | Manually trigger a consolidation cycle (Force Sleep). |
| `memory_stats` | Check memory health (fragmentation, usage). |

## Installation

### Prerequisites
- Python 3.10+
- OpenAI API Key (for embeddings & summarization)

### Setup

```bash
# 1. Install dependencies
pip install -e .

# 2. Run the server
python3 run_server.py
```

## Configuration

Add to your `~/.openclaw/config/mcp_servers.json` (if using manually):

```json
{
  "dream-memory": {
    "command": "python3",
    "args": ["/path/to/skills/mcp-memory-service/run_server.py"],
    "env": {
      "OPENAI_API_KEY": "sk-..."
    }
  }
}
```

## Heartbeat (Circadian Rhythm)

It is recommended to trigger a sleep cycle **once every 24 hours** (or after heavy tasks).

Add to `HEARTBEAT.md`:
```markdown
## Sleep Cycle (3:00 AM)
- Check if `dream-memory` is ready.
- Call `trigger_sleep(depth="deep")`.
- Review `memory/dreams/last_dream.md` upon waking.
```

---
*Forked from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service), adapted for OpenClaw by Xiao-I.*
