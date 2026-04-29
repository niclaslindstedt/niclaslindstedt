<div align="center">

[![CV](https://img.shields.io/badge/niclaslindstedt.se-111?style=for-the-badge&logoColor=white)](https://niclaslindstedt.se)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/niclaslindstedt/)
[![crates.io](https://img.shields.io/badge/crates.io-e6832a?style=for-the-badge&logo=rust&logoColor=white)](https://crates.io/users/niclaslindstedt)
[![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=for-the-badge&logo=pypi&logoColor=white)](https://pypi.org/user/niclaslindstedt/)
[![DockerHub](https://img.shields.io/badge/DockerHub-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/u/niclaslindstedt)

</div>

## Agentic coding, from the shell

> A small Rust-first stack for working with AI coding agents the way you'd work with any other unix tool — provider abstraction, captured workflows, scoped permissions, sandboxed execution. The CLI is where agents meet git, CI, and oncall, so it has to be boring, fast, and unsurprising.

<table>
<tr>
<td width="33%" valign="top">

### <a href="https://github.com/niclaslindstedt/zag"><img src="https://img.shields.io/badge/zag-f78166?style=flat-square&logo=rust&logoColor=white" height="24" /></a>

**One CLI for every coding agent.**

Wraps Claude Code, Codex, Gemini CLI, Copilot CLI, and Ollama behind a single command. Switch providers with `-p`, use size aliases (`small`/`medium`/`large`) instead of model names, or let the LLM auto-select. Adds `spawn`/`wait`/`collect`/`pipe` for multi-agent orchestration, git-worktree and Docker sandbox isolation, schema-validated JSON output, and a remote HTTP/WebSocket server.

`cargo install zag`

[![crates.io](https://img.shields.io/crates/v/zag?style=flat-square&color=e6832a)](https://crates.io/crates/zag)
[![MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/niclaslindstedt/zag/blob/main/LICENSE)

<details>
<summary><b>Highlights</b></summary>

- Multi-agent orchestration primitives (`spawn`, `wait`, `collect`, `pipe`)
- Git worktree & Docker sandbox isolation
- Schema-validated JSON output, unified session logs
- Remote access via HTTP/WebSocket server
- SDKs for TypeScript, Python, C#, Swift, Java & Kotlin

</details>

</td>
<td width="33%" valign="top">

### <a href="https://github.com/niclaslindstedt/zig"><img src="https://img.shields.io/badge/zig-6e40c9?style=flat-square&logo=rust&logoColor=white" height="24" /></a>

**Capture, share, replay agent workflows.**

Sits on top of **zag**. Describe a multi-step workflow in natural language, freeze it as a TOML-based `.zwf` DAG with variables, conditions, retries, and race groups, then replay it anywhere with `zig run`. Ships with an HTTP API and an embedded React chat UI for designing workflows interactively.

`cargo install zig-cli`

[![crates.io](https://img.shields.io/crates/v/zig-cli?style=flat-square&color=6e40c9)](https://crates.io/crates/zig-cli)
[![MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/niclaslindstedt/zig/blob/main/LICENSE)

<details>
<summary><b>Highlights</b></summary>

- Natural-language workflow capture
- Portable `.zwf` format with variables, conditions & dependencies
- Race groups, retry with model escalation
- Multi-provider steps (Claude, Codex, Gemini, Copilot, Ollama)
- Workflow packaging & validation

</details>

</td>
<td width="33%" valign="top">

### <a href="https://github.com/niclaslindstedt/zad"><img src="https://img.shields.io/badge/zad-2ea043?style=flat-square&logo=rust&logoColor=white" height="24" /></a>

**Scoped, signed agent permissions.**

A finer-grained alternative to MCP for connecting agents to Discord, GitHub, Slack, and other services. Permissions live in Ed25519-signed policies stored in the OS keychain, so an agent with filesystem access can't silently widen its own scope. New providers are a single Rust trait implementation away.

`cargo install zad`

[![crates.io](https://img.shields.io/crates/v/zad?style=flat-square&color=2ea043)](https://crates.io/crates/zad)
[![MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/niclaslindstedt/zad/blob/main/LICENSE)

<details>
<summary><b>Highlights</b></summary>

- Service configs instead of long-lived MCP processes
- Ed25519-signed policy files in the OS keychain
- Fine-grained scopes beyond what upstream APIs expose
- Discord, GitHub, Slack, and pluggable providers
- Audit trail of who authorised what, when

</details>

</td>
</tr>
</table>

<br>

<details>
<summary><b>More tools in the stack</b></summary>
<br>

| | Project | Description |
|---|---|---|
| <img src="https://img.shields.io/badge/-Rust-000?style=flat-square&logo=rust&logoColor=white" /> | [ztf](https://github.com/niclaslindstedt/ztf) | E2E testing where TOML scenarios run programmatic arrange/act/assert checks, then hand fuzzy verdicts to an AI reviewer when regex assertions can't cleanly decide. Machine-readable output plugs into other tooling. |
| <img src="https://img.shields.io/badge/-Rust-000?style=flat-square&logo=rust&logoColor=white" /> | [oss-spec](https://github.com/niclaslindstedt/oss-spec) | Bootstraps and validates open-source repos against a shared spec — license, docs, CI, release pipelines, agent conventions, GitHub remote — from a freeform prompt. Existing repos get auto-fixed or one issue filed per violation. |
| <img src="https://img.shields.io/badge/-Python-3775A9?style=flat-square&logo=python&logoColor=white" /> | [juris](https://github.com/niclaslindstedt/juris) | Git-native open database for Swedish law. Eight collectors over Riksdagen, Regeringen, Domstolsverket, JO/JK, EUR-Lex, CURIA, and HUDOC, normalised to Markdown + JSON across 21 document types. |
| <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> | [blog](https://github.com/niclaslindstedt/blog) | Static personal blog where each post can ship a technical and a non-technical version under one slug. A Vite extractor walks the markdown tree, validates frontmatter, and emits a single JSON consumed by a terminal-themed React UI. No CMS, no runtime server. |
| <img src="https://img.shields.io/badge/-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" /> | [dotnet-oauth2-server](https://github.com/niclaslindstedt/dotnet-oauth2-server) | Full ASP.NET Core implementation of OAuth 2.0 (RFC 6749) — authorization-code, client-credentials, password, and refresh-token grants, JWT bearer tokens, scopes, audit logging, Postgres persistence, Blazor WebAssembly admin UI. |
| <img src="https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" /> | [docker-backup](https://github.com/niclaslindstedt/docker-backup) | Containerised backup tool for Docker volumes and host folders. GPG-encrypted, signed, sfv-verified archives; cron-driven retention; pauses sibling containers around the backup window. Multi-arch images on Docker Hub. |

</details>

<br>

<div align="center">

[![GitHub streak](https://github-readme-streak-stats.herokuapp.com/?user=niclaslindstedt&theme=github-dark-blue&ring=6e40c9&fire=f78166&currStreakLabel=f78166)](https://github.com/niclaslindstedt)

</div>
