
### Does Glint need GitLab Premium or Ultimate?

No. It uses only webhooks and REST API endpoints available on the free tier (CE). It works the same on EE.

### Does it work with GitLab.com?

Glint is built and tested for self-hosted GitLab, but it only needs a reachable base URL, a token and webhooks, so pointing `GITLAB_BASE_URL` at `https://gitlab.com` should work as long as GitLab.com can reach Glint over the internet. Put it behind HTTPS and use a signing token.

### Does it work with GitHub, Bitbucket or Gitea?

No. The webhook payloads and API calls are GitLab-specific.

### What does it cost to run?

The service itself is tiny (a Node.js process using tens of MB of memory). The running cost is the AI provider: one request per opened MR and one per release, each with up to about 20,000 characters of diff. With Anthropic (the default, replies limited to 1,024 output tokens), see [Anthropic's pricing](https://www.anthropic.com/pricing) for the model you choose and set a spend limit in the Anthropic Console. With a local model through Ollama there is no per-request cost, only your own hardware.

### Which model does it use?

`claude-sonnet-4-6` unless you set `ANTHROPIC_MODEL`; any Claude model your key can access works. With the OpenAI-compatible provider it uses whatever you set in `OPENAI_MODEL`.

### Can I use OpenAI, a local model or Ollama?

Yes, since v0.1.20. Set `AI_PROVIDER=openai-compatible` and point `OPENAI_BASE_URL` at any server that implements the OpenAI Chat Completions API: OpenAI, a local Ollama, LM Studio, vLLM, OpenRouter or Gemini's OpenAI-compatible endpoint. See [Configuration → AI providers](Configuration#ai-providers). Only Anthropic and Ollama are tested by the maintainers, and Azure OpenAI isn't supported yet. Expect weaker summaries from small local models.

### Is my code sent anywhere?

Yes: to the configured AI provider, and only there. That is the Anthropic API by default, or the server at `OPENAI_BASE_URL`. If that server is a local model on your own network, your code doesn't leave it. Each MR summary sends the MR's title, description, author, branches and diff (truncated at 20,000 characters by default); each release sends commit messages and the diff between releases. Nothing is stored by Glint. See [Security → Data sent to the AI provider](Security#data-sent-to-the-ai-provider).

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
| Diff text sent to the model | 20,000 characters (`MAX_DIFF_CHARS`) |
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

Only in code, in `webhook-receiver/src/services/prompts.ts` (shared by both providers). Configurable prompt templates are planned (Phase 2).

### Can I run it on a Raspberry Pi?

Yes. The image is published for `linux/arm64` as well as `linux/amd64`.

### How are versions numbered?

Glint follows [Semantic Versioning](https://semver.org/); v1.0.0 is the first stable release. Every merge into `main` cuts a release: normally the next patch (`v1.0.0` → `v1.0.1`), or a minor or major version when the CHANGELOG says so. See [CI/CD and Releases](CI-CD-and-Releases).

### Was Glint written with AI?

Partly. Much of the code, tests and documentation was written with [Claude Code](https://claude.com/claude-code) and then reviewed and maintained by a human; those commits carry a `Co-Authored-By: Claude` trailer. That is separate from Glint's runtime use of the Claude API.
