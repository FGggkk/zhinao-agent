# Zhinao v0.1 Product Scope

## 1. Project Positioning

Zhinao is a cognitive and action-integrated personal agent designed to
serve as both a long-term digital companion and a computer-operation
orchestrator.

It maintains a consistent identity, understands the user's long-term
goals and working habits, and coordinates tools such as browsers,
terminals, Codex, document-processing services, and GitHub.

## 2. Core Capabilities

### 2.1 Companionship and Cognition

- Maintain a consistent personality.
- Remember long-term user goals and preferences.
- Preserve project and conversation continuity.
- Provide appropriate reminders and suggestions.
- Learn reusable working habits under user review.

### 2.2 Execution and Computer Control

- Read and manage files in approved workspaces.
- Operate browsers for information retrieval.
- Execute restricted terminal commands.
- Coordinate Codex for software-development tasks.
- Process Word and other document files.
- Support Git and GitHub workflows.
- Record tool operations and request approval for risky actions.

## 3. Core Demonstration Workflow

The v0.1 demonstration will complete the following workflow:

1. Read a project requirement document.
2. Retrieve relevant user and project memory.
3. Inspect the local Git repository.
4. Create a feature branch.
5. Invoke Codex to modify the project.
6. Run tests and inspect the diff.
7. Update a Word document copy.
8. Request user approval.
9. Commit the approved changes.
10. Save the execution result as project memory.

## 4. Included in v0.1

- OpenClaw-based runtime exploration
- Consistent personality configuration
- User and project memory
- Browser, file, terminal, and Codex tools
- Basic Word document processing
- Risk-based approval
- Execution audit logs
- Candidate Skill generation
- GitHub-based development workflow

## 5. Excluded from v0.1

- Mobile applications
- Full desktop visual control
- 3D avatars
- Emotion recognition
- Autonomous modification of active Skills
- Multi-device synchronization
- Fully autonomous background operation
- Complex multi-agent swarms

## 6. Acceptance Criteria

- Complete one end-to-end multi-tool workflow.
- Maintain project context across sessions.
- Never overwrite formal documents without approval.
- Record every tool operation.
- Require approval for high-risk actions.
- Provide rollback for Git and document changes.
- Pass the predefined end-to-end test scenarios.