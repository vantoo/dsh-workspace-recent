# dsh-workspace-recent

A DeepSeek Harness plugin bundle that adds a **WorkSpace (recent sessions)** grouping mode to the sidebar.

## Behavior

- Adds a fourth choice to **View options → Group by**: **按工作区（最近会话）** / **WorkSpace (recent sessions)**.
- Keeps the same sibling Workspace sections as **WorkSpace**, but orders them by the newest `updatedAt` among the Workspace's currently visible Sessions (newest first).
- A Workspace without a visible Session follows in Host order; **Ungrouped** always stays last. Ties keep the caller's order.
- The existing three grouping modes and all Session ordering behavior are unchanged.
- Workspace header dragging is disabled in this mode because Session activity determines the order.

## Compatibility

This bundle is a fork of the 0.3.0-rc.5 built-in `@deepseek-ai/dsh-client-ui-workspace` client plugin. Its patch disables that built-in row and mounts the fork as `ui-workspace-recent`, reusing its slots, service, locale namespace, and persisted view store. It requires DSH 0.3.0-rc.5; disable it in the Plugins page to restore the built-in view.

## Install from GitHub

In DSH 0.3.0-rc.5, open **Plugins → Add plugin** and enter the repository URL:

```
https://github.com/vantoo/dsh-workspace-recent
```

or a commit-pinned spec (recommended if you want DSH's Git update flow):

```
github:vantoo/dsh-workspace-recent#<commit-sha>
```

or from the CLI:

```sh
dsh plugin --profile <profile> add https://github.com/vantoo/dsh-workspace-recent
```

The built `lib/` output is committed, so installation does not run a build script.

## Update checking

DSH only treats Git installs pinned to a full 40-character commit as updatable.
To get version checks in **Plugins → Discover**, enable the experimental
**Custom plugin index** bundle, then add this repository (or its root `index.json`)
as an index source:

- `https://github.com/vantoo/dsh-workspace-recent`
- `https://raw.githubusercontent.com/vantoo/dsh-workspace-recent/main/index.json`

`index.json` lists released commits. For a new release: bump the package version,
commit, update `index.json`, push, and tag the commit (for example `v0.1.1`).

## Development

The source is copied from the installed DSH 0.3.0-rc.5 `ui-workspace` package, with the grouping change added in `src/client/tree.ts`, `src/client/stores.ts`, and `src/client/rows/WorkspaceBrowser.tsx`. Build the browser bundle with `tsdown.config.ts`; the build expects the matching 0.3.0-rc.5 package sources and client build toolchain. `lib/index.js` is the host half and `lib/client.js` is the browser bundle.

## Credits

Based on `@deepseek-ai/dsh-client-ui-workspace` from DeepSeek Harness (MIT). See [LICENSE](LICENSE).
