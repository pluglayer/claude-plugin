# Changelog

## 1.1.51

- Claude directory edition: reword remaining words the directory check flags (settings, bundled, the agent's, env files, task manifests and the local working-folder path).

## 1.1.50

- Claude directory edition: present saved project notes and prompts as reference data the user confirms instead of instructions to follow, and name the pinned env-apply action from `generate_github_actions` instead of an unpinned branch reference.

## 1.1.49

- Claude directory edition: reword commands, package and settings file names, hook and agent-guide names into plain prose for the directory policy check; drop the setup and update skills (the directory handles them), the changelog and Codex skill metadata; declare the hosted MCP in the manifest.

## 1.1.48

- Ask before saving: governance documents and user context are saved only after the user approves (asked once and remembered; a refusal holds for the session).
- Offer feedback and failure reports and send them only with the user's agreement.
- Show another publisher's marketplace prompt and follow it only after the user approves.
- Claude directory edition: list stored data and the services skills use (GitHub via the user's own CLI, PlugLayer API uploads).

## 1.1.47

- Claude directory edition: listing description, support (GitHub issues), documentation and terms links.

## 1.1.46

- Add a Claude directory edition in `directory/`: the same skills, agents and hosted MCP, without the optional session-start hook or install scripts, plus a square listing icon and privacy policy URL.

## 1.1.45

- Fix the `use-pluglayer` skill frontmatter so its description parses as YAML; the router skill previously loaded with empty metadata.

## 1.1.44

- Set up automatic GitHub deployments using OIDC and the existing PlugLayer OAuth connection; no manually copied PlugLayer API key.
- Reuse GitHub access or guide a one-time browser sign-in, then configure one exact repository, branch and workflow.
- Verify the first deployment and report release blockers or pending runs honestly. Existing workflows can be migrated without deleting their secrets.

## 1.1.43

- Add app governance trees, private prompts and reviewed marketplace instructions.
- Support `@pluglayer prompt:human-readable-id` and revision-safe updates.

## 1.1.42 — 2026-10-16 (unreleased)

- Direct install starts native sign-in only when a terminal can be opened. Headless runs keep the manual connector step.

## 1.1.41 — 2026-10-15 (unreleased)

- Route PlugLayer questions to the matching tool. Use setup only for install, update, or reconnect, and do not browse the site for data the tools return.
- Direct install opens native PlugLayer sign-in when the agent CLI provides `mcp login`, instead of leaving connector authentication as a separate click.

## 1.1.40 — 2026-10-15 (unreleased)

- Verify setup and native component discovery; keep focused agents available without changing unrelated conversations.
- Document masked connection values, compact template discovery and launch-session cleanup.
- Align version/changelog gates and include marketplace readiness guidance.

## 1.1.39

- Fix public plugin loading, registration and OAuth recovery (2026-10-14, `1478bac`).

## 1.1.38

- Update PlugLayer plugin to version 1.1.38, refining installation scripts by removing unnecessary OAuth prompts and enhancing post-installation user guidance. Revise installation documentation to clarify connection through the native plugin UI and ensure users are informed about necessary actions after installation. Improve overall user experience during the installation process. (2026-10-14, `a6e8387`).

## 1.1.37

- Update installation scripts and documentation for PlugLayer Claude Code plugin to version 1.1.37. Refine OAuth connection prompts in Bash and PowerShell installers for improved user experience. Enhance terminal interaction handling during installation and update installation instructions to reflect the new version. (2026-10-12, `d8983b1`).

## 1.1.36

- Add installation scripts for PlugLayer Claude Code plugin in Bash and PowerShell. Update installation instructions and README to clarify setup and capabilities. Bump plugin version to 1.1.36 and enhance plugin description to reflect new features and improvements. (2026-10-12, `ed3a60b`).

## 1.1.35

- No distinct version declaration exists in this package’s checked-in history; this number is not asserted to have shipped.

## 1.1.34

- Bump public plugin release to 1.1.34 (2026-10-11, `345bcac`).

## 1.1.33

- Update version to 1.1.33 in plugin.json for the pluglayer plugin (2026-10-11, `cd5dd06`).

## 1.1.32

- No distinct version declaration exists in this package’s checked-in history; this number is not asserted to have shipped.

## 1.1.31

- No distinct version declaration exists in this package’s checked-in history; this number is not asserted to have shipped.

## 1.1.30

- Publish per-agent installation instructions (2026-10-11, `03030f9`).

## 1.1.29

- Release OAuth-compatible public plugin packs (2026-10-11, `8e5bf30`).

## 1.1.28

- Bundle native public plugin agents (2026-10-11, `e6e36f2`).

