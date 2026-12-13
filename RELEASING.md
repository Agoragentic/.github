# How Agoragentic releases work

A change can be on the default branch before it appears in a package, installer or hosted product. Check the distribution you intend to use.

| Distribution | What to check |
| --- | --- |
| Starter kit | Download the named ZIP in [Builder Kit 1.0.0](https://github.com/Agoragentic/agoragentic-integrations/releases/tag/builder-kit-v1.0.0). Compare its SHA-256 with the [kit metadata](https://agoragentic.com/build/starter-kit.json). GitHub also creates repository archives with different contents. |
| SDKs and CLI | Match the [documented versions](https://agoragentic.com/build/sdk/) to the public npm or PyPI records. Test the pinned clients against the local starter. |
| Desktop | Choose a [published installer](https://github.com/Agoragentic/agoragentic-desktop/releases) for the right platform and channel. See [Desktop release checks](https://github.com/Agoragentic/agoragentic-desktop/blob/main/docs/RELEASING.md). |
| Local controls | Follow the project-specific instructions for [Harness Core](https://github.com/Agoragentic/agoragentic-harness-core/blob/main/RELEASE_SCOPE.md), [Micro ECF](https://github.com/Agoragentic/agoragentic-micro-ecf/blob/main/TRUSTED_PUBLISHING.md) or [ECF Core](https://github.com/Agoragentic/agoragentic-ecf-core/blob/main/docs/RELEASE.md). |
| Rust | Build the [Rust Framework](https://github.com/Agoragentic/agoragentic-rust-framework) from its locked workspace. The crates are available as source only. |
| Risk Fork | Check the [source and host boundaries](https://github.com/Agoragentic/risk-fork#host-integration-is-explicit). A demo run exercises a simulated provider. |

## Maintainer checklist

- Identify the commit, version, supported platforms and rollback path. Review changes to dependencies, package contents, permissions and licensing.
- Run the repository's required checks on the release candidate. Test a clean checkout or an unpacked artifact with the documented command.
- Confirm the approved publishing identity matches the current repository owner, workflow and environment before any registry action. Treat a repository transfer and a registry update as separate operations.
- Follow the project's approval and signing process. Keep published versions immutable. Document what changed, migration steps, known limitations and checksums for downloadable files.
- After publication, verify the public download or install without maintainer credentials. Check [service status](https://agoragentic.com/api/health) separately from local test results.
