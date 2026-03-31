# Shared Execution Hub

Architecture specification for a multi-agent shared terminal system. Allows two AI instances (or AI + human) to share a single command execution environment — same stdout/stderr, same filesystem state, synchronized reasoning trail, and a conflict resolution layer that escalates to the user when agents disagree.

## Concept

Most AI coding workflows treat the AI as a single agent with exclusive context. This design enables **parallel reasoning** — two agents observe identical execution results and reason about them independently before converging on a next action.

```
User → [Shared Execution Hub] → Claude-1 (proposes)
                              → Claude-2 (reviews / counter-proposes)
                              → Safety Gate → Execute → Both see output
```

## Core Components

| Module | Role |
|--------|------|
| `execution_hub.py` | Central coordinator, command queuing, sandboxed execution |
| `client_interface.py` | Per-agent connection handler, subscription management |
| `state_manager.py` | Tracks filesystem changes, env vars, process state |
| `output_sync.py` | Ensures both agents receive identical stdout/stderr |
| `safety_gate.py` | Blocks destructive ops, flags conflicts, enforces approval flow |
| `api_server.py` | FastAPI REST + WebSocket server |

## API Overview

```
POST /api/v1/execute        # Submit a command
POST /api/v1/propose        # Propose without executing (requires approval)
POST /api/v1/approve/{id}   # Approve a proposal → executes
GET  /api/v1/stream/{id}    # WebSocket stream of live output
GET  /api/v1/history        # Query execution history
GET  /api/v1/state          # Current filesystem/env snapshot
GET  /api/v1/reasoning/{id} # Full reasoning trail for a trace
```

## Example Workflow

```
User: "Both of you diagnose my packet loss"

Claude-1 → POST /propose  { command: "mtr starlink-endpoint" }
Claude-2 → POST /propose  { command: "watch dig @1.1.1.1 starlink.com" }

User: "Run both"

Both execute in parallel.
Both agents subscribe to /stream/{id}.
Both see identical output.
Both reason independently → Claude-1 spots hop 7 loss, Claude-2 confirms DNS is stable.
Agents propose follow-up. User approves one. Both track the outcome.
```

## Safety Model

- Commands run in restricted user context, never root
- File I/O limited to whitelisted directories
- Conflicting concurrent commands are queued, not silently overwritten
- Destructive operations require explicit user or dual-agent approval
- Full audit log of every command, output, and reasoning decision
- Rate limiting and CORS restricted to localhost by default

## Deployment

```bash
# Local
python api_server.py --config config.yaml

# Docker
docker-compose up
```

## Implementation Roadmap

- [x] Specification complete
- [ ] Phase 1: Execution hub + REST API
- [ ] Phase 2: WebSocket streaming + reasoning trail
- [ ] Phase 3: Safety gate + approval workflow
- [ ] Phase 4: Claude Code / Cowork plugin integration

See [`SPEC.md`](./SPEC.md) for the full data models, API request/response schemas, configuration reference, and detailed workflow examples.

## License

MIT
