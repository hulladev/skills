# Agent skills for `@hulla/*`

Consumer skills for building applications with `@hulla/*`. Each skill teaches package-specific architecture and usage decisions, with links to focused official documentation. This repository contains instructions and references, without package source code or build artifacts.

## Available skills

| Skill | Use it for | Compatibility |
| --- | --- | --- |
| [api](skills/api/SKILL.md) | Shared contracts, server implementations, typed clients, and host adapters. | `@hulla/api` 2.x; reviewed against 2.0.0. |
| [ui](skills/ui/SKILL.md) | Building and redesigning application screens with editable source components, shared themes, and accessible interactions. | Astro, React, Solid, and React Native registries; reviewed against the `@hulla/ui` 0.0.2-beta.1 workspace and `hulla` CLI 0.0.0-beta.2. |
| [db](skills/db/SKILL.md) | Schemas, server transactions, restricted handlers, generated live clients, auth, and migrations. | Reviewed against `@hulla/db` 0.1.2; inspect matching framework bindings. |
| [style](skills/style/SKILL.md) | Shared class pipelines, variant inference, custom merging, and native style composition. | Reviewed against `@hulla/style` 0.5.0 and `@hulla/style-native` 1.0.0. |
| [control](skills/control/SKILL.md) | Explicit Result outcomes, exception conversion, transformations, and async payload handling. | Reviewed against `@hulla/control` 0.0.3. |
| [args](skills/args/SKILL.md) | CLI argument shapes, argv boundaries, commands, casing, and supplied/omitted input validation. | Reviewed against `@hulla/args` 0.0.4. |
| [gittar](skills/gittar/SKILL.md) | Snapshot downloads, subpath copying, source/ref isolation, and cache freshness. | Reviewed against `@hulla/gittar` 0.0.4; Bun-based implementation. |

Skill IDs use the package's unscoped name, such as `api` for `@hulla/api`. The [Agent Skills naming rules](https://agentskills.io/specification#name-field) permit lowercase letters, numbers, and hyphens, so scoped npm names cannot be used as skill IDs.

Compatibility records describe the guidance's target, not a guarantee for every future release. Each skill starts by inspecting the consumer's installed version or registry source. UI props and available components come from the installed source; matching names across frameworks do not imply identical APIs.

## Install

From your application directory, use the [skills CLI](https://github.com/vercel-labs/skills) to choose skills and supported coding agents:

```sh
npx skills add hulladev/skills
```

For Codex, install an individual skill into the current project:

```sh
npx skills add hulladev/skills --skill api -a codex
npx skills add hulladev/skills --skill ui -a codex
```

The external installer requires Node.js 22.20 or later. It also supports other agents, including Claude Code and Cursor; choose the appropriate agent in its interactive setup. These skills use the portable [Agent Skills format](https://agentskills.io/specification) and require no MCP server or executable helper.

Install only the skills your project uses. For example, add database and styling guidance for Codex:

```sh
npx skills add hulladev/skills --skill db --skill style -a codex
```

For a reproducible starting point, install from a tagged snapshot:

```sh
npx skills add https://github.com/hulladev/skills/tree/v0.3.0/skills/db -a codex
```

Retain the selected skills and any installer lockfile in the consumer project. Review updates against your installed package versions before applying them; check your installer's behavior when updating a pinned source.

If your app uses `@hulla/ui` source components, point agents to the `ui` skill in your project's `AGENTS.md`. This is especially useful when the components live in the consumer's source tree and there is no `@hulla/ui` entry in its dependencies.

### Updating an earlier installation

Since `v0.3.0`, skill IDs and directories use the short names above. Older tagged snapshots retain names such as `hulla-api`. Install the renamed skill, then review and remove the previous entry with your installer so the project does not load both copies. Existing application dependencies are unaffected.

### Manual installation for Codex

Clone this small repository outside your application and check out a reviewed tag or commit. Copy the entire chosen skill directory into your application's `.agents/skills/` directory:

```text
your-app/
  .agents/skills/
    api/SKILL.md
    ui/
      SKILL.md
      references/native.md
```

Copy only the skills you use. Preserve any existing skill with the same name until you have reviewed the differences. Codex discovers skills in [supported project locations](https://learn.chatgpt.com/docs/build-skills); cloning this repository elsewhere does not activate them in your application.

These are consumer instructions. Repository contributor guidance belongs in the relevant package repository. Installation does not change package dependencies, application code, or project instruction files by itself; inspect the chosen installer's changes.

## Keeping guidance current

- Maintain each workflow here. Keep the detailed API reference and examples in the package documentation, and link to the relevant Markdown pages instead of copying entire manuals.
- Record the target version and reviewed source revision in skill metadata. Check the installed declarations and component source before applying online documentation, which can describe a newer release.
- Update affected skills when a package changes its public API, architecture, or consumer setup. Preserve guidance for incompatible package majors in tagged snapshots.
- Tag skills releases independently from package releases. `v0.3.0` is a skills catalog release, not a package version. Individual skill metadata records the revision when that skill last changed.
- Validate frontmatter and relative references, then try relevant prompts in an isolated consumer project. Record what was actually exercised; format validation alone does not establish behavioral reliability.

Useful evaluation prompts include adding a browser-callable API endpoint without importing server code into the browser, handling an expected not-found response, composing a settings form from installed UI components, and adapting a web composition to native components using their real props.

For the other packages, useful cases include adding an authorized live database query without network I/O in its handler, defaulting a missing CLI option while preserving equals-form casing, consuming a Result with an async payload, distinguishing class deduplication from Tailwind conflict resolution, and copying a pinned repository subdirectory without sharing a cache across refs.

## License

[MIT](LICENSE).
