# skillhub-ops (Hermes Agent plugin)

Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder through the skills repository, keep every project in sync with the library, add a library skill to a project, give a person a read-only key, and check what is installed and what can be updated.

## Install

Recommended (git-clone install, if this bundle is pushed to its own repo):

```bash
hermes plugins install <org>/skillhub-ops
```

Manual (flattened) install:

```bash
mkdir -p ~/.hermes/plugins/skillhub-ops
cp .hermes-plugin/plugin.yaml .hermes-plugin/__init__.py ~/.hermes/plugins/skillhub-ops/
cp -r skills ~/.hermes/plugins/skillhub-ops/
```

## Skills (2)

- `examples` — Worked walkthroughs of the skillhub-ops plugin with demo data: first setup of a machine, publishing a skill to the shared shelf, improving a skill once and updating it in every project, and handling a client-name refusal or a local-changes conflict. Use when the user asks for "an example of publishing a skill", "show me how the skill library works step by step", "walk me through the sync", or «покажи пример, как залить skill в библиотеку», «пример обновления skill во всех проектах».

- `skillhub-library` — Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder, keep every project in sync with the library, add a library skill to a project, pin a version, give a person a read-only key, and check what is installed and what can be updated. Use when the user asks to "publish this skill", "push the skill to the library", "update the skill in all projects", "add a skill from the library", "which skills are installed", "give a colleague a key to the library", "what is on the shared shelf", "pin a skill version", or mentions a shelf, the skills repository or agents-store. Russian examples: «залей skill», «залей skill в библиотеку», «обнови skill во всех проектах», «полка», «ключ библиотеки», «добавь skill из библиотеки в проект».


## Not carried over

- 5 command(s) — no Hermes manifest equivalent

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/skillhub-ops
