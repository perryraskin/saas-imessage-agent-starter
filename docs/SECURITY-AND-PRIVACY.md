# Security and privacy

## Threat model

Treat provider payloads, user messages, attachments, model output, tool input, tool output, web previews, analytics, and delivery callbacks as untrusted.

Primary risks include forged/replayed webhooks, recycled phone numbers, cross-account bindings, prompt injection, authorization drift, duplicate writes, misleading completion claims, sensitive lock-screen previews, crawler disclosure, provider log exposure, and test traffic reaching real users.

## Required controls

- Verify signed raw webhooks, strict schema, partner, event freshness, size, and supported chat type.
- Encrypt private provider payloads before durable workflow storage.
- Hash sender handles with a keyed secret; store only the minimum display suffix.
- Bind channels through a signed-in, expiring, single-use consent flow.
- Reauthorize every tool at execution time.
- Use least-privilege tools instead of database/model credentials.
- Make writes idempotent, transactional, audited, and undoable where promised.
- Handle STOP, resume, rate limits, quiet hours, and unlink deterministically.
- Keep URLs, OG metadata, logs, errors, and analytics privacy-minimized.
- Isolate canary accounts/numbers and flag test analytics.
- Keep the provider canary disabled by default, protect it with an independent operator secret, and allow it to target only a dedicated canary binding.
- Add kill switches for inbound processing, outbound delivery, and proactive messages.

## PostHog MCP Analytics

The starter emits canonical `$mcp_tool_call` events only when PostHog is configured. Summaries deliberately exclude raw messages, account/resource identifiers, financial or plan values, feedback content, URLs, signed tokens, tool results, and provider errors.

Review event samples before production. Document retention and access. Exclude test accounts from default product KPIs.

## High-risk actions

Do not enable purchases, payments, signatures, contract acceptance, permission/role changes, destructive deletion, export/sharing of private data, or third-party messages merely because the user is authenticated. Design a separate risk-appropriate workflow.

## Eve session policy

The agent explicitly requests Workflow retention `0`: the World deletes completed or failed run payloads and stream chunks. Completed transcripts/results may become unreadable, while run metadata may remain for the World's default period; exported traces are not deleted by this setting. Use a World that supports retention enforcement. Persist required domain records and audit history through the canonical SaaS adapter, not completed Eve transcripts.

Sessions use a 30-day **idle** timeout (not an absolute lifetime), and active turns do not expire. Each continuation window pauses before another model call once reported input reaches two million tokens, including cache reads. A user-approved continuation starts a new window; channels that cannot ask fail instead. This is a token guard, not a guaranteed dollar ceiling, and subagents inherit the check rather than sharing an atomic global quota. The starter does not author subagents. Review these bounds before adding them or enabling real provider delivery.

## Dependency security

Workflow 5.5 authenticates local queue deliveries with an app-generated key stored in the Workflow data directory. Keep queue authentication enabled, share the local data directory only with trusted Workflow tooling, and never commit the queue key or generated Workflow state.

Use Next.js 16.5.3 or a later patched release. Version 16.5.2 adds fixes for Server Action redirect credential leaks, unsafe build-output directories, duplicate-query proxy authorization bypasses, cross-origin prefetch injection, streaming HEAD cancellation, image optimization denial of service, and Turbopack certificate trust. Version 16.5.3 includes these fixes. Version 16.4.5 fixes cache isolation, forwarded-response framing, image content detection, and internal cookie-header disclosure issues. Keep its `@next/env` and platform SWC packages aligned through the lockfile.

Keep `pnpm-workspace.yaml` security overrides and the lockfile together. Undici 7.x resolves to at least 7.30.1, Eve's Undici 8.x resolves to 8.12.2, and vulnerable Zod 4.x versions resolve to 4.6.7. These floors address HTTP-client security issues and oversized-collection validation exhaustion without changing package major versions. The devalue override applies only below 5.9.3 so Workflow can use its required 6.x serializer. Remove overrides only after the upstream dependency graph resolves to safe versions; verify with `pnpm audit` and `pnpm check`.

Cross-spawn 7.x resolves to at least 7.1.1 to fix Windows batch-file command and argument injection (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, and GHSA-w3gc-668g-rf8f). Pass a single program name or path as the command, with arguments supplied separately; compound command strings now fail with `ENOENT` on Windows. It rejects line breaks in commands and arguments executed through `cmd.exe`; do not bypass that rejection or pass untrusted input to an explicit shell. Gateway 4.0.159 also limits buffered streaming events to prevent an incomplete event from exhausting process memory.

Vite used by the test tooling resolves to 8.3.7 with patched Rolldown 1.2.19. This fixes network-exposed development-server code execution (GHSA-p4f5-76q4-ffq7). Keep development servers bound to loopback; do not expose them with `--host` or `server.host` on an untrusted network. The 8.2.5 backport was unavailable from npm when this floor was set.

Gateway 4.0.178 redacts Anthropic MCP authorization tokens in telemetry copies of requests and batches. When a Vercel runtime OIDC token is available, Gateway also sends it as `x-vercel-oidc-token` to the exact HTTPS AI Gateway origin (`https://ai-gateway.vercel.sh`), including alongside API-key authentication; custom origins do not receive this automatic header. Keep the configured Gateway origin trusted and do not forward provider credentials to arbitrary URLs. Local OIDC refresh may use a trusted Vercel CLI outside the checkout; the starter does not run a token refresh during its simulator builds.

WebSocket tooling (`ws` 8.x) resolves to 8.23.4 to address retained-buffer memory exhaustion, malformed-frame exceptions, unbounded decompression after payload rejection, and quadratic frame parsing. Keep payload limits enabled and preserve compression negotiation constraints.
