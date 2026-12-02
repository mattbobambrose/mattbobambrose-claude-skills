# mattbobambrose-claude-skills

Community marketplace for Claude Code plugins — code quality, documentation, testing, and more.

## Installation

Add this marketplace to your Claude Code installation:

```
/plugin marketplace add mattbobambrose/mattbobambrose-claude-skills
```

To install an individual plugin:

```
/plugin install code-quality@mattbobambrose-claude-skills
```

## Updating Plugins

Update all plugins from this marketplace:

```
/plugin marketplace update mattbobambrose-claude-skills
```

Update a single plugin:

```
/plugin update code-quality@mattbobambrose-claude-skills
```

## Plugin Catalog

| Plugin | Description | Skills | Category |
|--------|-------------|--------|----------|
| `code-quality` | Code review, bug finding, cleanup, naming checks, and secrets auditing | 5 | development |
| `documentation` | Generate and maintain inline docs, API documentation, READMEs, and llms.txt | 5 | documentation |
| `testing` | Suggest new tests and add tests to raise coverage | 2 | testing |
| `project-tools` | Suggest features, suggest plugins, draft commits, scaffold skills, audit skill types, validate marketplace, bump versions, generate changelogs, port skills, rename plugins, check git status, and capture future ideas | 12 | productivity |
| `kotlin-tools` | Kotlin/Gradle utilities — generate DTOs from JSON and add Maven dependencies | 2 | development |
| `hello-world` | Generate a hello world program in any language | 1 command | development |
| `learning` | Build a personalized course repo on any subject, write lessons on demand, and quiz yourself | 3 | productivity |
| `linear-bug-sweep` | Systematically work through Linear project issues: verify, fix, close, and track progress | 1 | productivity |
| `summarize-progress` | Summarize accomplishments from git history with motivational messaging | 1 | productivity |

## Plugins

### code-quality

Code review, bug finding, cleanup, naming checks, and secrets auditing.

```
/plugin install code-quality@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/find-bugs` | Review the codebase for bugs and write findings to bugs-summary.md |
| `/fix-bugs <bug-numbers>` | Fix specified bugs from bugs-summary.md and add tests to verify fixes |
| `/cleanup` | Scan the codebase for cleanup opportunities and apply safe fixes |
| `/check-naming [file\|package\|project]` | Check variable names in project source files for appropriateness and suggest improvements |
| `/check-secrets` | Check git history and working tree for committed secrets files or .env files, and ensure they are covered by .gitignore |

### documentation

Generate and maintain inline docs, API documentation, READMEs, and llms.txt.

```
/plugin install documentation@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/add-docs [directory-or-file]` | Add inline doc comments to source files that are missing them |
| `/update-docs [output-dir]` | Create or update Markdown documentation for the project's public API and modules |
| `/update-readme` | Analyze the codebase and update the README with accurate, up-to-date content |
| `/generate-llms-txt [output-dir]` | Generate llms.txt (and optionally llms-full.txt) following the llms.txt standard for LLM-friendly project discovery |
| `/update-project-docs` | Update README.md, CLAUDE.md, and llms.txt in one pass |

### testing

Suggest new tests and add tests to raise coverage.

```
/plugin install testing@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/suggest-tests` | Suggest new tests to write based on existing source code and test coverage |
| `/add-tests` | Add additional tests to raise test coverage |

### project-tools

Suggest features, suggest plugins, draft commits, scaffold skills, audit skill types, validate marketplace, bump versions, generate changelogs, port skills, rename plugins, check git status, and capture future ideas.

```
/plugin install project-tools@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/suggest-features` | Analyze the project and existing functionality to suggest new features worth adding |
| `/suggest-plugins` | Analyze the project and existing plugins to suggest new plugins worth adding |
| `/draft-commit [file-path]` | Draft a commit message, show changed files, and optionally commit |
| `/create-skill <name> [description]` | Scaffold a new skill or command with correct structure, auto-determining the appropriate type |
| `/audit-skill-type` | Analyze each skill in the marketplace and recommend whether it is better suited as a skill or command |
| `/version-bump` | Detect which plugins changed and bump versions in both plugin.json and marketplace.json |
| `/validate-marketplace` | Validate that marketplace.json, plugin.json files, and README are consistent and complete |
| `/changelog [plugin-name] [since-tag-or-date]` | Generate a changelog from git history grouped by plugin and version |
| `/port-skill <source-path-or-url> <target-plugin>` | Port a skill from an external source into the marketplace with full wiring |
| `/rename-plugin <old-name> <new-name>` | Rename a plugin across all marketplace files including directory, catalog, and README |
| `/git-check` | Report uncommitted changes and unpushed commits in the current repo |
| `/idea <idea text>` | Capture a future idea mid-conversation into FUTURE_IDEAS.md at the project root without derailing the current task |

### kotlin-tools

Kotlin/Gradle utilities — generate DTOs from JSON and add Maven dependencies.

```
/plugin install kotlin-tools@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/add-dto [FileName.kt] [json-string]` | Create a Kotlin serializable DTO data class from a JSON string |
| `/add-dependency <group:artifact> [group:artifact ...]` | Add a Maven dependency to the Kotlin project's Gradle version catalog and build file |

### hello-world

Generate a hello world program in any language.

```
/plugin install hello-world@mattbobambrose-claude-skills
```

| Command | Description |
|---------|-------------|
| `/hello-world [language]` | Generate a hello world program in a specified programming language |

### learning

Build a personalized course repo on any subject, write lessons on demand, and quiz yourself.

```
/plugin install learning@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/teach-me [topic]` | Build a personalized course repo that teaches a subject from history and fundamentals through advanced application |
| `/next-lesson [module]` | Write out the next outlined module in a course repo created by teach-me |
| `/quiz-me [module]` | Quiz the user on written modules of a course repo and record the results |

### linear-bug-sweep

Systematically work through Linear project issues: verify, fix, close, and track progress.

```
/plugin install linear-bug-sweep@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/sweep` | Systematically work through Linear issues from a project one by one — verifying, fixing, or closing each with build verification and status updates |

### summarize-progress

Summarize accomplishments from git history with motivational messaging.

```
/plugin install summarize-progress@mattbobambrose-claude-skills
```

| Skill | Description |
|-------|-------------|
| `/summarize-progress [today \| yesterday \| last week \| last month \| date]` | Summarize what the user accomplished over a time period based on git history and provide motivational messaging |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new plugins and skills to this marketplace.
