## Style

Use <https://github.com/purplenoodlesoop/ai_dart_linter/blob/master/SKILL.md>

## Packages

- `pure` with <https://github.com/purplenoodlesoop/pure/blob/master/SKILL.md>
- `fn` with <https://github.com/purplenoodlesoop/fn/blob/master/SKILL.md>
- `freezed`
- `json_serizalizable`
- `stream_transform`
- `fast_immutable_collections` instead of regular collections, EVERYWHERE. No usage of List, Map, etc.
- `mark` for logging

## Approach

- ALL models of product types (Only with single constructor) using freezed
- ALL Json Serialization using json_serializable
- ALL Unions (sum types) using pure with:

- ALL side effects are wrapped in fn, either Fx or StreamFx
- Style should be functional, with no mutable state, and no side effects outside of fn. This means that all functions should be pure, and any side effects should be wrapped in fn.
- Files should be relatively small, not more than 200 lines, and should be organized by feature rather than by type. For example, instead of having a `models` folder and a `services` folder, you should have a `user` folder that contains all the models, services, and other code related to the user feature.
