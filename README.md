# RN2KMP Agent Skills

Agent Skills for migrating a React Native app to Kotlin Multiplatform and Compose Multiplatform one screen at a time.

## Install

From the React Native project you want to work on, install for Claude Code and Codex with the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add rn2kmp/skills --skill react-native-to-kmp -a claude-code -a codex -y
```

Keep only the `-a` option for the agent you use. Add `-g` for a user-wide install. To preview the catalog, run `npx skills add rn2kmp/skills --list`.

In Claude Code, use `/react-native-to-kmp`. In Codex, invoke `$react-native-to-kmp`. Try a request like:

> Use react-native-to-kmp to migrate the order detail screen to Compose. Keep the existing route and show how we can switch back during rollout.

## Catalog

| Skill | When to use it |
| --- | --- |
| [react-native-to-kmp](skills/react-native-to-kmp/SKILL.md) | Move an existing screen to Compose while keeping the route and back stack in React Native. |

## Repository structure

```text
skills/<name>/SKILL.md      # portable entry point
skills/<name>/references/  # topic-specific instructions loaded on demand
evals/                    # scenarios for testing the skills
```

Use the [Agent Skills specification](https://agentskills.io/specification). Each skill lives in its own folder and the `name` in its YAML frontmatter matches the folder name. Keep the workflow in `SKILL.md` and link to local references for details the agent only needs in certain cases. Put reusable scripts or assets inside the skill that uses them.

The initial skill covers brownfield migration. A stack decision for a new mobile app and scaffolding a new KMP app are candidates for separate skills once each has its own workflow and evaluation scenarios. Claude Code and Codex marketplace manifests can point to the same `skills/` catalog if native plugin distribution is added.

## Development

```sh
npx skills add . --list
```

Use the [migration evaluation scenarios](evals/react-native-to-kmp.md) on a clean checkout before claiming a skill works end to end. Record the agent and model, repository revision, commands run and results by platform.

[RN2KMP documentation](https://rn2kmp.dev/) · [Pokédex migration example](https://github.com/rn2kmp/demo-pokedex)
