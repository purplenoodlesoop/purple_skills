# purple_skills

This repository is a library of skill files. Each subdirectory represents a domain and contains a `SKILL.md` with conventions, preferred libraries, and patterns for that domain.

## Dynamic discovery

Do not assume you know what skills exist. Before starting work in any domain, check whether a relevant `SKILL.md` is present:

```
<domain>/SKILL.md
```

If one exists, read it and follow its guidance for the entire session. Skills take precedence over generic defaults.

## Composition

Skills compose. When working in a domain, read all applicable skills from the root down to the most specific path and apply them together. More specific skills extend and override more general ones — they do not replace them entirely.

Some skills declare dependencies on external skills (e.g. a URL or path to another `SKILL.md` outside this repository). When a skill references an external dependency, fetch and apply it as part of the composition chain.

