# Hi, I'm Loveca

**Backend & agent infrastructure engineer** · Peking University

Contributing to [bytedance/deer-flow](https://github.com/bytedance/deer-flow) ([15 merged PRs](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3ALoveca)) and [Apache Maka](https://github.com/apache/maka) ([7 merged](https://github.com/apache/maka/pulls?q=is%3Apr+is%3Amerged+author%3ALoveca)).

> Previously engineered at **Amazon**, **Alibaba (Taobao & Tmall)**, **Tencent**, and **Xiaohongshu** — trading systems, database infra, and GPU inference.

## Open source: DeerFlow

[DeerFlow](https://github.com/bytedance/deer-flow) is ByteDance's open-source long-horizon agent harness: LangGraph-driven runs with sandboxes, memory, subagents, skills, and an IM gateway. My merged work, by area:

- **Agent runtime** — start subagent execution timeouts at admission, so queued subagents are no longer charged for wait time ([#8356](https://github.com/bytedance/deer-flow/pull/8356)); authorize local-file acceptance checks before metadata probes ([#8595](https://github.com/bytedance/deer-flow/pull/8595)); reject a rollback after an interrupted cancel instead of returning 202 ([#8941](https://github.com/bytedance/deer-flow/pull/8941), +1,511 lines / 12 files).
- **Goal synthesis for IM channels** — `/goal from-chat`: turn a multi-turn conversation into an executable goal, with PII redaction before truncation, CAS-guarded checkpoint reservation, and explicit 409/403 failure modes for concurrent writes and unauthorized calls ([#8200](https://github.com/bytedance/deer-flow/pull/8200), +2,071 lines / 19 files).
- **Skill self-evolution** — an evidence-gated propose → evaluate → apply → rollback example: deterministic static evaluation on frozen skill bundles, content-addressed revisions, and an append-only rollback chain ([#7984](https://github.com/bytedance/deer-flow/pull/7984)).
- **IM channels** — parse Feishu post attachments from the top-level files array ([#8190](https://github.com/bytedance/deer-flow/pull/8190)).
- **Sandbox** — fixes across the local sandbox, remote providers, and the provisioner:
  - **Provisioner & Kubernetes** — strip the provisioner API key on both sides of the shared secret ([#8651](https://github.com/bytedance/deer-flow/pull/8651)); verify the Kubernetes API certificate when its address is overridden ([#8881](https://github.com/bytedance/deer-flow/pull/8881), +1,535 lines); roll back only the Pod this request created ([#8700](https://github.com/bytedance/deer-flow/pull/8700)).
  - **Network egress & policy** — screen embedded IPv4 destinations in the egress proxy address check ([#8617](https://github.com/bytedance/deer-flow/pull/8617)); bound network-policy event history and fail closed on database errors ([#8670](https://github.com/bytedance/deer-flow/pull/8670)).
  - **File handling** — reject non-regular files (FIFOs, devices) when the local sandbox reads or downloads ([#8779](https://github.com/bytedance/deer-flow/pull/8779)); preserve non-UTF-8 bytes in E2B append ([#8765](https://github.com/bytedance/deer-flow/pull/8765)).
  - **Remote providers** — keep user-uploaded data files searchable ([#8720](https://github.com/bytedance/deer-flow/pull/8720), +1,999 lines / 21 files).
- **Egress hardening** — return explicit errors for malformed URLs in the SSRF guard ([#8079](https://github.com/bytedance/deer-flow/pull/8079)).

[All merged PRs →](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3ALoveca) · [Open →](https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Aopen+author%3ALoveca)

Open for review:

- **Sandbox start timeout** — bound local sandbox startup so a hung start fails instead of blocking the run ([#8924](https://github.com/bytedance/deer-flow/pull/8924)).

Larger features in flight (temporarily closed under the project's open-PR limit; reopening as slots free up):

- **Incognito chats** — a storage boundary that keeps incognito threads out of persistent memory and history ([#8516](https://github.com/bytedance/deer-flow/pull/8516), +6,658 lines / 122 files).
- **Sidebar reordering** — user-defined entry order with overflow entries collapsed into a More group ([#8315](https://github.com/bytedance/deer-flow/pull/8315), +4,690 lines / 30 files).
- **Context window composition** — a live breakdown of what occupies the model's context, right in the composer ([#8237](https://github.com/bytedance/deer-flow/pull/8237), +2,989 lines / 39 files).

## Open source: Apache Maka

[Apache Maka (Incubating)](https://github.com/apache/maka) is a high-performance agent workspace in Rust that keeps a complete record of everything it did. My merged work, by area:

- **Goal lifecycle** — settle a removed Session's Goal before retirement ([#7728](https://github.com/apache/maka/pull/7728)); key the rebuilt schedule index by session id ([#7540](https://github.com/apache/maka/pull/7540)); pause a Goal when its continuation loses GoalStatus ([#7496](https://github.com/apache/maka/pull/7496)); keep goal deadlines that were crossed during a tick ([#7421](https://github.com/apache/maka/pull/7421)); decode Goals persisted before #7047 ([#7420](https://github.com/apache/maka/pull/7420)).
- **Runtime robustness** — keep a bounded retry when background producers fail to read the store ([#7418](https://github.com/apache/maka/pull/7418)).
- **TUI** — compose bandless selection and focus marks ([#7225](https://github.com/apache/maka/pull/7225)).

[All merged PRs →](https://github.com/apache/maka/pulls?q=is%3Apr+is%3Amerged+author%3ALoveca)

Open for review:

- **Bot worker watches** — repair unreadable or stale watches ([#7494](https://github.com/apache/maka/pull/7494)).
- **Workbench terminal** — keep the terminal following output across delayed scroll reports ([#7214](https://github.com/apache/maka/pull/7214)).

Also writing [tiny-claude-code](https://github.com/Loveca/tiny-claude-code), a 21-chapter build-it-yourself guide to the internals of a coding agent — the same layer I work on upstream.

📫 [chitoge0508@gmail.com](mailto:chitoge0508@gmail.com)