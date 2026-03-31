# Shared Terminal System Specification

## Overview
A unified execution layer that allows two independent Claude instances (or Claude + another AI) to:
1. Share command execution context
2. View identical output streams
3. Reason about results independently
4. Coordinate on follow-up actions
5. Maintain state across reasoning cycles

## Architecture

### Core Components

#### 1. **Execution Hub** (`execution_hub.py`)
Central coordinator that:
- Receives commands from multiple clients
- Executes in isolated, logged sandbox
- Returns standardized output to all connected clients
- Maintains execution history + state
- Provides real-time streaming for long-running processes

#### 2. **Client Interface** (`client_interface.py`)
Allows each Claude instance to:
- Submit commands with metadata (reasoning context, priority)
- Subscribe to execution streams
- Query history
- Tag outputs with reasoning source
- Acknowledge/reject proposed actions

#### 3. **State Manager** (`state_manager.py`)
Tracks:
- File system changes
- Environment variables
- Process status
- Execution history with timestamps
- Reasoning trail (which Claude suggested what, when)

#### 4. **Output Synchronizer** (`output_sync.py`)
Ensures both instances see:
- Identical stdout/stderr
- Same file states
- Identical timing information
- Unified reasoning thread (who said/did what, in order)

#### 5. **Safety Layer** (`safety_gate.py`)
Guards against:
- Conflicting concurrent commands
- Destructive operations without explicit confirmation
- Resource exhaustion
- Network exfiltration
- Privilege escalation

---

## Data Model

### Command Structure
```json
{
  "command_id": "uuid",
  "timestamp": "ISO8601",
  "source_ai": "claude-1|claude-2|user",
  "command": "bash command string",
  "reasoning_context": "why this command matters",
  "priority": "high|normal|low",
  "safety_level": "critical|standard|info",
  "dependencies": ["command_id1", "command_id2"],
  "timeout_seconds": 30,
  "tags": ["network", "filesystem", "parse", "validate"]
}
```

### Execution Result
```json
{
  "command_id": "uuid",
  "exit_code": 0,
  "stdout": "command output",
  "stderr": "error output if any",
  "duration_ms": 234,
  "timestamp": "ISO8601",
  "side_effects": {
    "files_created": ["path1", "path2"],
    "files_modified": ["path3"],
    "env_vars_set": ["VAR1"],
    "processes_spawned": ["pid1"]
  },
  "state_snapshot": {
    "cwd": "/home/user/project",
    "env": {key: value},
    "visible_files": ["file1", "file2"]
  }
}
```

### Reasoning Trail
```json
{
  "trace_id": "uuid",
  "exchanges": [
    {
      "sequence": 1,
      "ai_source": "claude-1",
      "reasoning": "I propose running this diagnostic because...",
      "command": "command_id_abc",
      "timestamp": "ISO8601"
    },
    {
      "sequence": 2,
      "ai_source": "claude-2",
      "response": "I agree/disagree because...",
      "counter_proposal": "command_id_def or null",
      "timestamp": "ISO8601"
    },
    {
      "sequence": 3,
      "ai_source": "user|auto",
      "action": "approved|rejected|modified",
      "executed_command": "command_id_abc",
      "timestamp": "ISO8601"
    }
  ]
}
```

---

## API Specification

### 1. Submit Command
```
POST /api/v1/execute

Request:
{
  "command": "ls -la /path",
  "source_ai": "claude-1",
  "reasoning_context": "Checking directory structure",
  "wait_for_result": true,
  "timeout": 30
}

Response:
{
  "command_id": "uuid",
  "status": "queued|executing|completed",
  "result": {...execution_result...}
}
```

### 2. Stream Command Output
```
GET /api/v1/stream/{command_id}

WebSocket subscription to real-time output
Returns: {type: "stdout|stderr|exit", data: "...", timestamp: "..."}
```

### 3. Query Execution History
```
GET /api/v1/history?limit=50&tags=network&source=claude-1

Response:
{
  "executions": [...array of execution_result objects...],
  "total": 150,
  "has_more": true
}
```

### 4. Get Reasoning Trail
```
GET /api/v1/reasoning/{trace_id}

Response:
{
  "trace_id": "uuid",
  "exchanges": [...reasoning_trail...],
  "consensus": "approved|disagreed|escalated",
  "final_action": "command_id"
}
```

### 5. Propose vs Execute
```
POST /api/v1/propose

Request:
{
  "command": "rm -rf /tmp/old",
  "source_ai": "claude-1",
  "reasoning": "Cleaning old artifacts",
  "requires_approval": true
}

Response:
{
  "proposal_id": "uuid",
  "status": "pending_approval",
  "other_ai_input": {
    "claude-2": {
      "opinion": "I agree because...",
      "approved": true
    }
  }
}

POST /api/v1/approve/{proposal_id}
-> Executes the command
```

### 6. Current State Snapshot
```
GET /api/v1/state

Response:
{
  "cwd": "/home/user/project",
  "environment": {...},
  "filesystem": {
    "recent_changes": [...],
    "watched_paths": {...}
  },
  "processes": [...],
  "last_updated": "ISO8601"
}
```

---

## Workflow Examples

### Example 1: Dual-Claude Diagnostic (Network)
```
User: "Both of you diagnose my Starlink packet loss"

[Timeline]
1. Claude-1 proposes: "Run mtr to starlink endpoint"
   -> POST /api/v1/propose {command: "mtr ...", reasoning: "..."}

2. Claude-2 sees proposal (subscribed to /api/v1/stream/proposals)
   -> Responds: "Good, I also want to check DNS resolution simultaneously"
   -> POST /api/v1/propose {command: "watch dig @1.1.1.1 starlink.com", ...}

3. User/System: "Approve both"
   -> Both commands execute in parallel
   -> Both Claudes see identical output via /api/v1/stream/{command_id}

4. Claude-1 analyzes: "Packet loss pattern suggests ISP-level issue at hop 7"
5. Claude-2 analyzes: "DNS queries show 120ms latency, but dig latency is stable"

6. Claude-1 proposes: "Try changing DNS to 8.8.8.8"
7. Claude-2 agrees/disagrees with reasoning

8. User: "Run it"
   -> Executed, both see results, both reason about improvement
```

### Example 2: Conflict Resolution
```
Claude-1: "Let's optimize gaming latency by disabling IPv6"
Claude-2: "I recommend keeping IPv6 but deprioritizing it"

Both proposals queued.

System shows:
- Claude-1 reasoning: "IPv6 adds complexity, MW2019 uses IPv4"
- Claude-2 reasoning: "IPv6 can coexist; disabling may break future apps"

Reasoning trail recorded. User decides. Chosen action executed.
Both see outcome. Both can adjust future reasoning.
```

### Example 3: Long-Running Process with Dual Analysis
```
User: "Profile CPU + network during a game session"

Claude-1: "Start profiler: perf record -e cycles,net_dev_xmit,net_dev_recv ..."
  -> POST /api/v1/execute {command: "perf record ...", wait: false}
  -> command_id: perf_001

[30 second game session...]

Claude-2: "While that runs, let me check thermal state"
  -> POST /api/v1/execute {command: "sensors && cat /proc/cpuinfo | grep temp", wait: true}
  -> Returns thermal baseline

[After session...]

Claude-1: "Kill profiler and analyze"
  -> POST /api/v1/execute {command: "pkill perf", wait: true}
  -> POST /api/v1/execute {command: "perf report", wait: true}

Both see output. Each reasons independently.
Claude-1: "CPU cycles cluster around frame render, looks normal"
Claude-2: "Thermal baseline is good; no throttling during session"

User: "Should I tune anything?"
Both Claude instances reason from shared data.
```

---

## File Structure

```
shared-terminal/
├── execution_hub.py          # Main coordinator
├── client_interface.py        # Client connection handler
├── state_manager.py           # State tracking
├── output_sync.py             # Sync mechanism
├── safety_gate.py             # Validation layer
├── api_server.py              # REST + WebSocket server (FastAPI)
├── requirements.txt           # Python dependencies
├── config.yaml                # Configuration
├── docker-compose.yml         # Container setup (optional)
└── tests/
    ├── test_execution.py
    ├── test_sync.py
    ├── test_safety.py
    └── test_api.py
```

---

## Configuration (`config.yaml`)

```yaml
execution:
  timeout_default: 30
  timeout_max: 300
  sandbox_mode: true
  working_directory: /home/claude/workspace
  allowed_dirs:
    - /home/claude/workspace
    - /home/claude/projects
    - /tmp
  blocked_commands:
    - rm -rf /
    - shutdown
    - reboot

safety:
  require_approval_for:
    - destructive_operations
    - network_changes
    - system_config_changes
  approval_sources: [user, claude-consensus]
  conflict_resolution: escalate_to_user

history:
  max_records: 10000
  retention_days: 30
  log_file: /var/log/shared-terminal/execution.log

api:
  host: 127.0.0.1
  port: 8888
  cors_origins: ["http://localhost:*"]
  rate_limit: 100_requests_per_minute

sync:
  heartbeat_interval_ms: 500
  state_snapshot_interval_ms: 2000
  reasoning_trail_enabled: true
```

---

## Implementation Roadmap

### Phase 1: Core Execution (Week 1)
- [ ] Execution hub + command queuing
- [ ] Basic bash execution + output capture
- [ ] State snapshots
- [ ] REST API endpoints 1-3

### Phase 2: Synchronization (Week 2)
- [ ] WebSocket streaming
- [ ] Reasoning trail capture
- [ ] Dual-AI visibility into execution
- [ ] Conflict detection

### Phase 3: Safety + Approval (Week 3)
- [ ] Safety gate implementation
- [ ] Proposal/approval workflow
- [ ] Consensus detection
- [ ] Audit logging

### Phase 4: Integration (Week 4)
- [ ] Claude Cowork plugin (if available)
- [ ] Claude Code integration
- [ ] CLI client for manual submission
- [ ] Documentation + examples

---

## Deployment Options

### Option A: Local (for Colton's setup)
```bash
# Run on Windows WSL2 or native Linux
python api_server.py --config config.yaml
# Access via http://localhost:8888
```

### Option B: Container
```bash
docker-compose up
# Isolated, reproducible, portable
```

### Option C: Claude Code / Cowork
Embed as plugin:
- Both Claude instances have API access
- Shared execution context
- User can monitor reasoning trail

---

## Key Design Decisions

1. **Stateless API**: Each request includes enough context to execute independently. No session coupling.
2. **Transparent Logging**: Every command, every output, every reasoning decision is logged and queryable.
3. **Async Reasoning**: Claudes reason in parallel; system doesn't block on agreement.
4. **User as Final Arbiter**: Conflicts escalate to user; no AI override.
5. **Reproducibility**: Any execution can be re-run with identical context and history.

---

## Security Considerations

- Commands run in restricted user context (not root)
- File I/O limited to whitelisted directories
- Network access auditable (all DNS/TCP logged)
- No credential storage in history
- All outputs sanitized before logging
- Rate limiting on API
- CORS restricted to localhost by default

---

## Why This Works for Colton

- **Starlink + Network Optimization**: Both Claudes can propose diagnostics, run them, see results together
- **AR HUD Development**: One Claude reasons about architecture, another about implementation; both test code in shared context
- **School + Career Prep**: Parallel reasoning on technical decisions, learning strategies
- **Gaming Setup Tuning**: Real-time diagnostics with dual analysis
- **Philosophy + Systems Thinking**: Both can reason about design tradeoffs with shared experimental data

---

## Next Steps

1. **Review this spec** — does it match your mental model?
2. **Clarify priorities** — Phase 1 only? Full stack?
3. **Choose deployment** — Local Python, Docker, or Claude Code integration?
4. **Transmit to Claude Code/Cowork** with implementation instructions

Ready to build?
