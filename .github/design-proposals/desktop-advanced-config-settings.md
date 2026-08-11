# Discoverable advanced configuration in Codex Desktop

| | |
| --- | --- |
| Status | Proposal only; this change does not alter the shipped app |
| Tracks | This proposal and a future private Desktop implementation |
| Surface | Codex Desktop → Settings → Configuration |
| Scope | Supported user `config.toml` settings without an existing app control |

## Decision requested

Would maintainers accept the product and classification contract below for the
private Desktop implementation?

- **Accept:** invite or port the implementation in the Desktop source tree.
- **Adjust:** identify the eligibility rule, control behavior, naming, or scope
  to change.
- **Decline:** close the proposal without requiring an implementation review.

The Electron Desktop source is not present in this repository, so this pull
request deliberately stops at a reviewable product and implementation proposal.

## Duplicate check

Open and closed issues and pull requests were searched on 2026-08-11 for
`advanced settings`, `config.toml settings`, `config.toml GUI`, `settings UI`,
and related Desktop configuration terms. No existing request covers this
proposal's exact combination of an in-place Advanced settings section, a
no-duplicate disposition registry, typed controls, and schema-completeness
enforcement.

The closest requests are intentionally narrower or complementary:

| Related request | Why this proposal is not a duplicate |
| --- | --- |
| [#32220](https://github.com/openai/codex/issues/32220) — MCP server configuration in Settings | Requests a dedicated MCP configuration/authentication surface; this proposal excludes complex MCP tables |
| [#35548](https://github.com/openai/codex/issues/35548) — per-tool MCP configuration | Requests per-tool permission management and metrics; this proposal excludes that dedicated tool-management surface |
| [#26255](https://github.com/openai/codex/issues/26255) — effective config provenance | Requests a read-only CLI inspection command; this proposal is a typed Desktop editing surface |
| [#2760](https://github.com/openai/codex/issues/2760) — updated config keys | Requested configuration documentation and is closed; this proposal addresses native App discoverability |
| [#23499](https://github.com/openai/codex/issues/23499) — Plugins in Settings | Requests a dedicated Plugins view; this proposal routes plugin objects to that kind of dedicated surface instead of duplicating it |
| [#24961](https://github.com/openai/codex/issues/24961) — project-local override layer | Proposes a new config layer; this proposal does not change config precedence or add layers |

If maintainers identify a broader canonical request, this proposal should be
consolidated there rather than creating a parallel implementation lane.

## Summary

Add an **Advanced settings** section at the bottom of the existing
**Configuration** page. It exposes supported `config.toml` options that do not
already have a control elsewhere in Codex.

The proposal keeps one configuration destination and uses the existing Codex
settings patterns:

- a switch for booleans,
- a select for closed enums,
- a validated number field with units for numeric values,
- a path or token list for repeatable values, and
- a multiline editor for prompts and instructions.

It is not a raw TOML editor and does not auto-generate UI from every schema
node. A curated registry classifies every supported key, supplies user-facing
metadata, and prevents duplicate, unsafe, or unusable controls.

## Proposed settings UI

![Concept for Advanced settings at the bottom of Codex Desktop Configuration](assets/desktop-advanced-config-settings.png)

The mockup is a concept, not a shipping screenshot. It deliberately reuses the
existing page hierarchy, card rows, switches, selects, number fields, dividers,
spacing, and search behavior rather than introducing a separate Advanced
settings destination.

## Behavior contract

| Config state | Advanced settings behavior |
| --- | --- |
| Key already has an app control | Do not render a duplicate row |
| Supported, stable, user-editable key | Render the registry-defined typed control |
| No explicit user value | Show the effective value and its default or inherited source |
| Explicit user value | Show it as overridden and offer **Reset** |
| Managed requirement applies | Show the effective value read-only and identify it as managed |
| CLI-only setting | Keep it editable but label it **CLI only** |
| OS-specific setting | Show it only on that OS, or disabled with an explanation |
| Secret, credential, deprecated alias, or internal key | Exclude it with a registry reason |
| Complex object with a dedicated surface | Link to that surface instead of rendering a generic editor |
| Invalid draft | Keep the previous value and explain the validation failure inline |
| Config version changed externally | Refresh from disk and ask the user to retry; never overwrite silently |
| Successful edit | Write only the selected key and refresh its effective value and source |
| Reset | Remove the user override; never write a guessed default |

```mermaid
flowchart TD
    K["Supported config schema key"] --> E{"Existing app control?"}
    E -- "Yes" --> Existing["Classify: existing control"]
    E -- "No" --> S{"Safe, stable, and user-editable?"}
    S -- "No" --> Excluded["Classify: dedicated surface or excluded"]
    S -- "Yes" --> Typed["Render curated typed control"]
    Typed --> M{"Managed requirement?"}
    M -- "Yes" --> ReadOnly["Show effective value read-only"]
    M -- "No" --> Edit["Validate user edit"]
    Edit --> W["Write user config with expected version"]
    W --> C{"Version conflict?"}
    C -- "Yes" --> Refresh["Refresh and ask user to retry"]
    C -- "No" --> Effective["Show new effective value and source"]
```

## Initial control registry

The mockup demonstrates a coherent first set of controls. The final registry
remains authoritative; these examples do not imply that other schema keys can
stay silently unclassified.

| Setting | Proposed control | Notes |
| --- | --- | --- |
| `sandbox_workspace_write.writable_roots` | Repeatable path picker | Normalize paths and reject duplicates |
| `sandbox_workspace_write.exclude_slash_tmp` | **Write access to /tmp** switch | UI value is the inverse of the stored `exclude_*` value |
| `sandbox_workspace_write.exclude_tmpdir_env_var` | **Write access to $TMPDIR** switch | UI value is the inverse of the stored `exclude_*` value |
| `allow_login_shell` | Switch | Preserve the effective default when no override exists |
| `background_terminal_max_timeout` | Number field in milliseconds | Validate bounds and show units |
| `tool_output_token_limit` | Number field in tokens | Reject negative and non-integer values |
| `project_doc_max_bytes` | Number field with byte units | The mockup formats the value as KB |
| `project_doc_fallback_filenames` | Token list | Add, remove, reorder, and reject duplicates |
| `project_root_markers` | Token list | Removing an override restores the default marker behavior |
| `history.persistence` | Select | Use the schema enum rather than a boolean approximation |
| `history.max_bytes` | Number field with **Unlimited** state | Keep unset distinct from an explicit number |
| `compact_prompt` | Multiline editor | Offer **Use default** by removing the override |
| `model_auto_compact_token_limit` | Number field with **Model default** state | Keep unset distinct from an explicit number |
| `tui.alternate_screen` | Select | Label the group **Codex CLI** |
| `tui.vim_mode_default` | Switch | Label as CLI-only |
| `tui.animations` | Switch | Label as CLI-only |

## Desktop implementation sketch

The public app-server already provides the required config seams:

- `config/read` returns the effective config and contributing layers.
- `configRequirements/read` exposes managed requirements.
- `config/value/write` writes one key to the user config.
- `config/batchWrite` applies atomic multi-key edits.
- writes reject managed values, non-user config paths, and stale expected
  versions.

The missing work belongs in the private Desktop UI: a curated metadata registry,
typed controls, validation, source labels, and tests. A new generic mutation RPC
or a schema-driven raw editor is not required.

Illustrative registry shape:

```ts
type AdvancedSettingSpec = {
  key: string;
  label: string;
  description: string;
  control: "switch" | "select" | "number" | "paths" | "tokens" | "text";
  surface?: "all" | "cli";
  platforms?: Array<"macos" | "linux" | "windows">;
  encode?: (uiValue: unknown) => unknown;
  decode?: (configValue: unknown) => unknown;
};
```

Every supported schema key should resolve to exactly one classification:

```ts
type ConfigKeyDisposition =
  | { type: "advanced-control"; spec: AdvancedSettingSpec }
  | { type: "existing-control"; destination: string }
  | { type: "dedicated-surface"; destination: string }
  | { type: "excluded"; reason: string };
```

A completeness test should fail when a newly supported key has no disposition.
That makes discoverability drift visible during development without forcing
unsafe UI generation at runtime.

## Acceptance tests

- A key with an existing app control never appears in Advanced settings.
- Every supported schema key has exactly one registry disposition.
- Boolean, enum, number, string, array, and path controls round-trip through the
  existing config RPCs.
- The `/tmp` and `$TMPDIR` controls correctly invert their stored `exclude_*`
  values in both directions.
- Missing values show their effective default or inherited value without
  writing to disk.
- **Reset** removes the user override and immediately shows the resulting
  effective value.
- Managed requirements are visible, attributed, and read-only.
- A stale expected version refreshes the UI and never overwrites an external
  edit.
- Validation or write failures preserve the prior value and surface a useful
  inline error.
- Editing one key preserves unrelated config values.
- Search matches both the friendly label and exact TOML key.
- CLI-only, OS-specific, and reload/restart behavior is accurately labeled.
- Keyboard navigation, focus restoration, screen-reader labels, and error
  announcements match the existing settings UI.

## Risk controls and non-goals

- **Duplicate controls:** the disposition registry has one owner for every key
  and links to existing settings where appropriate.
- **Unsafe schema generation:** controls are curated; the schema supplies types
  and drift detection, not user-facing copy or automatic exposure.
- **Secrets and credentials:** never render secret values or generic provider
  and authentication tables here.
- **Complex configuration:** MCP servers, model providers, agents, plugins, and
  similar objects keep dedicated management surfaces.
- **Layer confusion:** this proposal writes only the user config because the
  public write API intentionally rejects other config paths. Managed and
  inherited values remain visible but read-only.
- **Accidental config churn:** opening the page writes nothing; an edit changes
  only its key; reset removes only that override.
- **Surface mismatch:** TUI-only settings are explicitly labeled **CLI only**.
- **Undocumented security bypasses:** operating-system preferences that weaken
  Computer Use protected-target safeguards are excluded and require a separate
  private product/security review.
- **Raw TOML editing:** the existing **Open config.toml** action remains the
  escape hatch for unsupported or expert-only structures.

## Rollout and compatibility

This is additive UI over existing configuration behavior:

- existing `config.toml` files remain valid and are not rewritten on page open,
- users who never open Advanced settings see no behavior change,
- an absent key continues to use its current default or inherited value, and
- removing a control override restores existing resolution behavior.

The first release can ship the initial registry above while requiring explicit
dispositions for the remaining schema. That keeps the UI reviewable without
allowing unmapped keys to disappear silently as Codex evolves.

## Why this proposal is in the public repository

The public app-server owns the config read, requirements, validation, conflict,
and write behavior, but the final settings UI lives in the private Desktop
source. Keeping this proposal public gives reviewers a concrete visual,
classification policy, implementation seam, behavior contract, and test matrix
while making that boundary explicit.
