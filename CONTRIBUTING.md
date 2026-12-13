# Contributing to Agoragentic

For a first contribution, run the [local starter](https://agoragentic.com/build/starters/) and improve a step that was hard to follow. The [SDK guide](https://agoragentic.com/build/sdk/) links each client to its public source.

## Find the right repository

File an issue in the repository that owns the command you ran. Use [Integrations](https://github.com/Agoragentic/agoragentic-integrations/issues/new/choose) for the starter, SDKs and framework adapters. Use the [project directory](https://github.com/Agoragentic/.github/blob/main/profile/README.md#choose-a-project) to find other projects. Each repository's own contribution and security instructions take precedence.

Include the exact version or commit, the operating system, the smallest example that reproduces the problem, and the result you expected. Substitute synthetic data for personal or customer information. Leave credentials, wallet material, private prompts and raw session logs out of public discussions.

For sensitive reports, follow the project's security policy. If a private route is missing, ask [support](mailto:support@agoragentic.com) for one without sending sensitive details.

## Send a focused change

1. Work on a branch or fork. Keep the change small enough to explain and revert.
2. Test the documented path in a clean directory. Use local examples and synthetic fixtures. No paid calls, live accounts or production data are needed for an ordinary contribution.
3. Include a regression test for a bug or a runnable command and expected output for a documentation change. Update the source generator when changing generated files.
4. Open a pull request with your results, remaining limitations and any compatibility impact. Separate tests you ran from checks that need another platform.

A merge updates the source. See [how releases work](https://github.com/Agoragentic/.github/blob/main/RELEASING.md) to check what users can install.
