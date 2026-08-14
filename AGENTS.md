# Master AI CLI Agent Guidelines

## Agent Architecture
- The Master AI CLI operates as a local-first AI agent stack with multiple specialized subagents
- Agents communicate through a centralized message bus using JSON-serialized commands
- Each agent runs in its own process space for isolation and fault tolerance

## Subagent Communication
- Messages follow the format: `{ \"agent\": \"<name>\", \"command\": \"<action>\", \"data\": {...}, \"timestamp\": <iso> }`
- All agents must acknowledge message receipt within 500ms
- Failed message delivery triggers retry with exponential backoff (max 3 attempts)

## Data Flow Principles
- Input data flows: User → Interface Layer → Routing Engine → Specialist Agents → Output
- Agents must not modify shared state directly; use the state management system instead
- All data transformations must be pure functions where possible

## Safety Constraints
- No agent may execute commands with sudo privileges without explicit user confirmation
- File system operations are restricted to user-accessible directories only
- Network operations require whitelisted domains for outbound connections
- Memory access is bounded to prevent buffer overflow exploits

## Observability Requirements
- All agents must emit structured logs to the central observability system
- Performance metrics must be collected and made available via `/metrics` endpoint
- Error conditions must trigger alerts with contextual information for debugging
- Resource usage (CPU, memory, disk) must be reported every 30 seconds

## Development Lifecycle
- New agents must include integration tests with the message bus system
- All changes require code review by at least one other maintainer
- Documentation updates are mandatory for any public interface changes
- Version bumps follow semantic versioning based on breaking changes
