# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0b2] - 2026-12-16

### Added

- `is_model_class_frozen(cls)` and `is_field_frozen(cls, attr)`: public, class-level freeze predicates exported from `pydantic_jsonpointer`. `BaseModelAdapter.is_value_frozen` and `BaseModelAdapter.is_step_frozen` now apply the same rule (`is_step_frozen` reaches the whole-model half through `self.is_value_frozen`, so a subclass that overrides `is_value_frozen` changes both hooks), so code that has a model class but no instance (such as pydantic-jsonpatcher) can apply the same rule instead of restating it (#15).
- `walk(doc, pointer, *, resolver=None) -> Iterator[Ptr]`: the per-step form of `resolve`, exported from `pydantic_jsonpointer`. It yields the root `Ptr`, then one `Ptr` per token, each with its container, resolved key and accumulated freeze taint; `resolve` returns its last `Ptr`. Callers that need every step of a path (such as pydantic-jsonpatcher) no longer have to parse tokens themselves (#18).

### Changed

- The per-step walker (previously the private `_iter_resolve`, now `walk`) yields each step's `Ptr` before descending into it. When a non-final slot is missing, its `Ptr` is now yielded (with `exists() == False`) before `PointerNotFoundError` is raised, and changes made to the document between steps are seen by the rest of the walk. `resolve` and the helpers raise the same errors as before.

## [0.1.0b1] - 2026-11-29

First release.

### Added

- `Ptr` live cursor (frozen `@dataclass`, slotted) with `pointer` / `parent` / `key` / `is_root` / `is_frozen` properties; reads via `get()` / `try_get(default=...)` / `exists()`; mutations via `set` / `add` / `remove`. Root and frozen-target writes raise `RootRebindError` / `ImmutableTargetError` before the adapter call.
- `resolve(doc, pointer, *, resolver=None) -> Ptr` plus `get_value` / `set_value` / `add_value` / `remove_value` convenience helpers, all accepting the per-call `resolver` kwarg. `resolve(doc, JsonPointer("")).get()` returns the caller's original document, including `RootModel` instances and scalars, rather than the unwrapped inner value; resolving a non-empty pointer on a scalar raises `AdapterNotFoundError`.
- `pointer_from_model(model_or_cls, *, resolver=None) -> _ModelPath` — a type-safe builder that produces `JsonPointer` values by navigating Pydantic model fields via attribute access (`pointer_from_model(User).address.city`), list indexing (`[0]`), and raw token escape (`/ "token"`). Accepts both model classes and instances; for Union disambiguation, narrow with `isinstance` and re-enter on the narrowed value (ambiguous Unions raise `AttributeError`). Respects the same `FieldResolver` policies as `resolve()`.
- `pydantic_jsonpointer.mypy_plugin` — a mypy plugin that validates `pointer_from_model` chains at static-analysis time. Unknown-field access is reported as `[attr-defined]` at every depth (`pointer_from_model(M).a.b.c.typo` errors against the correct nested model); explicit `.__getitem__(0)` and implicit `[0]` are both validated (`pointer_from_model(Order).items[0].typo` errors against the item model); ambiguous BaseModel Union fields get an error that points to `isinstance` narrowing. Enable it in `mypy.ini` / `pyproject.toml` via `plugins = pydantic_jsonpointer.mypy_plugin`.
- `ContainerAdapter` runtime-checkable Protocol with eight methods, plus `register(cls, adapter, *, override=False)` and `adapter_for(value, *, resolver=None)` for pluggable container types. `adapter_for` walks `type(value).__mro__` and, when a non-None `resolver` is supplied, returns a per-call `BaseModelAdapter(resolver=resolver)` without mutating the registry.
- Optional `ContainerAdapter.is_value_frozen(value) -> bool` hook. A second freeze-taint source complementing `is_step_frozen` that propagates immutability across `unwrap` chains. The hook lives outside the runtime-checkable Protocol surface (probed via `getattr` in the walker), so adapters written against the canonical 8-method contract work unchanged.
- Built-in `DictAdapter` and `ListAdapter` auto-registered for `dict` and `list`. `ListAdapter` enforces RFC 6901 array-index shape: ASCII decimal digits only (non-ASCII Unicode decimals are rejected), no leading zero except single `"0"`, plus the `"-"` tail token; index methods reject `bool` keys.
- First-class Pydantic integration: `BaseModelAdapter` auto-registered against `pydantic.BaseModel` at package import (idempotent, so `importlib.reload` is safe). `FieldResolver` Protocol with three shipped policies — `ByAttribute`, `BySerializationAlias` (default), `ByValidationAlias` (handles `AliasChoices` and `AliasPath`).
- `RootModel` auto-unwrap via `_unwrap_to_fixed_point` (handles nested `RootModel`s). A depth cap of 64 prevents a misbehaving adapter from wedging traversal into an infinite loop; chains that fail to converge raise `PointerError`.
- Transitive frozen-field enforcement: `Field(frozen=True)` and `ConfigDict(frozen=True)` taint every descendant `Ptr` in the resolution path; writes raise `ImmutableTargetError`. This includes frozen `RootModel`s (whole-model `ConfigDict(frozen=True)` or `Field(frozen=True)` on `root`), whose descendants reached via `unwrap` are frozen too.
- Six-class error hierarchy with intentional multiple inheritance under stdlib types: `PointerError(Exception)`, `PointerNotFoundError(PointerError, KeyError)`, `AdapterNotFoundError(PointerError, TypeError)`, `InvalidTokenError(PointerError, ValueError)`, `RootRebindError(PointerError)`, `ImmutableTargetError(PointerError)`. `AdapterNotFoundError` raised during traversal names the pointer prefix that reached the un-adaptable value (e.g. `... at pointer '/items/0/payload'`; `at pointer ''` at the root).
- Public `__all__` enumerating 22 names re-exported from `pydantic_jsonpointer`.

### Changed

- `JsonPointer` now stores its reference tokens internally at construction time; the `tokens` property returns `tuple[str, ...]` instead of `list[str]`.
- `_pydantic_validate` no longer short-circuits on already-constructed `JsonPointer` instances; it always re-constructs via `cls(raw)` to ensure `_tokens` is valid.

### Known limitations

- The root `Ptr` (pointer `""`) cannot rebind the caller's variable; mutations raise `RootRebindError`. Callers must replace the document themselves.
