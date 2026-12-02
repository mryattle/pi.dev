# Pi configuration

Personal configuration and local extensions for [Pi](https://pi.dev/).

## Restore on another machine

1. Install Git, Node.js 24.15.0 or newer (required by `context-mode`), and Pi 1.2.0 or newer (required by `pi-subagents`). For example, with npm:

   ```sh
   npm install -g --ignore-scripts @earendil-works/pi-coding-agent
   ```

   See the [Pi installation instructions](https://github.com/earendil-works/pi#getting-started) for other options.

2. Clone this repository into `~/.pi`:

   ```sh
   git clone https://github.com/mryattle/pi.dev.git ~/.pi
   ```

   If `~/.pi` already exists, back it up or merge its contents manually before cloning. Do not overwrite an existing installation without checking it: it may contain credentials, sessions, or other local changes.

3. Start Pi in a project directory and authenticate using `/login`, or configure your provider's API key as described in the Pi documentation. Credentials are not included in this repository.

4. Pi installs the packages listed in `agent/settings.json` on startup. If necessary, run `pi update --extensions` to reconcile them. Check for installation or extension-loading warnings and use `/reload` in Pi after resolving them.

5. Check `agent/settings.json` and `durable-subagents/config.json` for models available to your account. The configured external editor is `nvim`; install it or change that setting if needed. The Herdr integration is inactive unless its environment variables are present.

6. In Pi, run `/lens-health` and `/subagents-doctor` to check the extensions, and ask Pi to run the `ctx_doctor` tool to check `context-mode`. Ask for a web search using a public, non-sensitive query to check web access. Inspect any warnings; individual language tools and search providers may need additional setup.

## Extensions and setup

The package list in `agent/settings.json` is the source of truth. In particular:

- `pi-lens` provides code navigation and diagnostics. Many language tools work without configuration, but some require project configuration or external tools; `/lens-tools` shows their availability.
- `pi-web-access` provides web search and content retrieval. Search can work without a separate API key via Exa or eligible Codex authentication. Optional provider settings and keys can be supplied in `agent/web-search.json`; keep this file private. Search queries and retrieved content may be sent to external providers.
- `pi-subagents` handles ordinary delegation, reviews and parallel work. `pi-durable-subagents` is intended for persistent, recoverable workflows. The orchestration policy is in `agent/AGENTS.md`; review and include it when committing the setup. Durable workflows pause when Pi quits under the current settings.
- `context-mode` manages large tool outputs and searchable context; its settings are in `agent/settings.json`.
- `@gotgenes/pi-permission-system` controls tool permissions; its configuration is in `agent/extensions/pi-permission-system/config.json`. Use `/permission-system` to open its settings.
- `pi-cc-header` customizes the header, and `pi-compact-tools` controls tool display. Run `/compact-tools` to choose a style; `agent/compact-tools.json` is restored with this repository.
- `pi-context-preview`, `ponytail` and the Tokyo Night theme provide context inspection, coding guidance and appearance respectively. Local extensions are in `agent/extensions/`.

## What is not restored

Authentication, session history, project trust decisions, cached model catalogs, installed package files, and durable-subagent execution state are kept local. Custom provider configuration in `agent/models.json` and optional web-access settings in `agent/web-search.json` are also excluded because they may contain secrets; recreate them separately if needed.

Package versions are not pinned in `agent/settings.json`, so a new machine may install newer versions. Review extensions and package sources before running configuration from a repository you do not trust.
