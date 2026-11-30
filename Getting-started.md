# First setup

Start with [the repository README](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/README.md) for requirements and quick-start commands. The core scripts require macOS or Linux and Python 3.10+. The MLX example targets Apple Silicon; Windows requires a reviewed port.

1. **Create a blank memory vault.** Follow [Shared memory](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/memory.md). Markdown is canonical; capture sources, publish sourced project notes with revision checks, and finish substantive work with a handoff.
2. **Load an appropriate coding model.** Follow [Local model setup](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/local-model.md). Check available memory and actual model/runtime compatibility. Start with conservative context and one request at a time.
3. **Connect your agents.** Follow [Agent integration](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/agents.md). Point all clients at the same vault; merge startup instructions and install the routing skill. The guide plans, reviews and independently tests; the local worker proposes bounded code.
4. **Open Model Desk.** Follow [Usage tracking](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/usage.md). The guide's example uses http://127.0.0.1:8768/. Keep the server running. Empty local history is normal on a new installation.
5. **Validate the workflow.** Run the included tests, then a real small local coding task with independent checks and a recorded review outcome. See [Validation scope](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/validation.md).

Background services and schedules are opt-in. Cloning the repository does not install an hourly collector or weekly model review. See [[Model reviews|Model-reviews]] for the ongoing comparison process and [Troubleshooting](https://github.com/akmenon1996/local-agent-setup-guide/blob/main/docs/troubleshooting.md) when setup fails.
