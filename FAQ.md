# FAQ

### Does Glint need GitLab Premium or Ultimate?

No. It uses only webhooks and REST API endpoints available on the free tier (CE). It works the same on EE.

### Does it work with GitLab.com?

Glint is built and tested for self-hosted GitLab, but it only needs a reachable base URL, a token and webhooks, so pointing `GITLAB_BASE_URL` at `https://gitlab.com` should work as long as GitLab.com can reach Glint over the internet. Put it behind HTTPS and use a signing token.

### Does it work with GitHub, Bitbucket or Gitea?

No. The webhook payloads and API calls are GitLab-specific.

### What does it cost to run?

The service itself is tiny (a Node.js process using tens of MB of memory). The running cost is the Anthropic API: one request per opened MR and one per release, each with up to about 20,000 characters of diff and up to 1,024 output tokens. See [Anthropic's pricing](https://www.anthropic.com/pricing) for the model you choose, and set a spend limit in the Anthropic Console.

### Which Claude model does it use?

`claude-sonnet-4-6` unless you set `ANTHROPIC_MODEL`. Any model your key can access works.

### Can I use OpenAI, a local model or Ollama?

Not yet. A provider abstraction with OpenAI, Azure OpenAI, Gemini and Ollama support is planned in Phase 4 of the [roadmap](https://github.com/smith8ca/Glint/blob/main/ROADMAP.md).

### Is my code sent anywhere?

Yes: to the Anthropic API, and only there. Each MR summary sends the MR's title, description, author, branches and diff (truncated at 20,000 characters); each release sends commit messages and the diff between releases. Nothing is stored by Glint. See [Security → Data sent to Anthropic](Security#data-sent-to-anthropic).

### Why didn't it comment when I pushed new commits?

Only opening or reopening an MR triggers a summary. Close and reopen the MR for a new one. See [Troubleshooting](Troubleshooting#nothing-happens-on-new-commits).

### Can it comment on specific lines?

Not yet; it posts one summary comment per MR. Inline comments are planned (Phase 2 of the roadmap).

### Will it overwrite my release notes?

Yes. On release creation Glint replaces the release description with the generated notes. Add your own text afterwards if you need it.

### What are the size limits?

| Limit | Value |
| :--- | :--- |
| Files per MR | First 100 |
| Diff text sent to Claude | 20,000 characters |
| Commit log for release notes | 15,000 characters |
| Commits for a first release | 100 |
| Releases searched for the previous one | 10 most recent |
| Output | 1,024 tokens |
| Webhook body | 100 KB |

### Can one instance serve many projects?

Yes. Add the webhook to each project (or the group), and make sure `GITLAB_TOKEN` has access to all of them. All projects must use the same webhook authentication mode and secret.

### Does it retry failed requests?

No. If GitLab or Anthropic returns an error during processing, Glint logs it and stops. Retries with backoff are planned (Phase 1 of the roadmap).

### Can I change the prompt?

Only in code, in `webhook-receiver/src/services/claude.ts`. Configurable prompt templates are planned (Phase 2).

### Can I run it on a Raspberry Pi?

Yes. The image is published for `linux/arm64` as well as `linux/amd64`.

### How are versions numbered?

Every merge into `main` adds one to the patch number (`v0.1.15` → `v0.1.16`). See [CI/CD and Releases](CI-CD-and-Releases).

### Was Glint written with AI?

Partly. Much of the code, tests and documentation was written with [Claude Code](https://claude.com/claude-code) and then reviewed and maintained by a human; those commits carry a `Co-Authored-By: Claude` trailer. That is separate from Glint's runtime use of the Claude API.
