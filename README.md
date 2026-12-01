# Pi configuration

Personal configuration and local extensions for [Pi](https://pi.dev/).

## Restore on another machine

1. Install Git, Node.js 22.19 or newer, and Pi. For example, with npm:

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

## What is not restored

Authentication, session history, project trust decisions, cached model catalogs, installed package files, and durable-subagent execution state are kept local. Custom provider configuration in `agent/models.json` is also excluded because it may contain secrets; recreate it separately if needed.

Package versions are not pinned in `agent/settings.json`, so a new machine may install newer versions. Review extensions and package sources before running configuration from a repository you do not trust.
