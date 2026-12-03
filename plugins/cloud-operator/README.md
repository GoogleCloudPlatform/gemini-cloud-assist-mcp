# Cloud Operator plugin

The `cloud-operator` plugin connects AI coding agents to the **Cloud Operator
Agent**, which designs, reviews, operates and troubleshoots infrastructure in
your Google Cloud projects.

Built on the open [Agent Plugins specification](https://agent-plugins.org/),
this plugin bundles the `cloud-operator` skills and the configuration for the
**Autocloud** MCP server into a single portable package.

--------------------------------------------------------------------------------

## Get started

Follow these steps in order. Each step ends with a link to the next one.

1.  [Check the prerequisites](#step-1-check-the-prerequisites): gcloud, your
    Google credentials and your organization access.
1.  [Remove an earlier install](#step-2-remove-an-earlier-install), only if
    you used one of the earlier `install.sh` installers.
1.  [Install the plugin](#step-3-install-the-plugin) in your agent.
1.  [Finish the setup](#step-4-finish-the-setup): only Codex needs one
    command.
1.  [Make your first call](#step-5-make-your-first-call).

--------------------------------------------------------------------------------

## Step 1: Check the prerequisites

The Autocloud server signs in with your Google credentials (Application Default
Credentials, ADC). On your machine you need the following.

#### 1.1 The Google Cloud CLI

Install the [Google Cloud CLI](https://cloud.google.com/sdk/docs/install)
(`gcloud`), and make sure it's on the `PATH` of the terminal you start your
agent from.

#### 1.2 Sign in

Sign in to gcloud, and create Application Default Credentials for the same
account:

```bash
gcloud auth login
gcloud auth application-default login
```

#### 1.3 Check your organization access

You get a personal operator agent in each Google Cloud organization you work
in, as long as an organization administrator has turned Google Cloud operator
on. You get access automatically in your own organization; in any other
organization, an administrator needs to grant you
`roles/geminicloudassist.user` on the organization.

If your organization blocks Application Default Credentials ("This app is
blocked" at `gcloud auth application-default login`), the server can't sign
in; ask your admin. If your agent is already running, restart it after you
change your credentials.

**Next:** if you used an earlier `install.sh` installer, go to
[Step 2](#step-2-remove-an-earlier-install). Otherwise, go to
[Step 3](#step-3-install-the-plugin).

--------------------------------------------------------------------------------

## Step 2: Remove an earlier install

> [!NOTE] Skip this step if you never installed Cloud Operator with one of the
> earlier per-client installers (`install.sh`).

The earlier copy would compete with this plugin for the same requests, and its
`autocloud` server entry would replace this plugin's. Remove it in each agent
where you installed it:

#### Remove from Claude Code

```bash
claude plugin uninstall cloud-operator@cloud-operator-marketplace
claude plugin marketplace remove cloud-operator-marketplace
claude mcp logout autocloud
claude mcp remove autocloud -s user
```

`claude mcp logout` revokes your sign-in, and `claude mcp remove` deletes the
server entry with what Claude Code stored for it. Then remove
`Read(~/.config/cloud-operator/**)` from `permissions.allow` in
`~/.claude/settings.json`.

#### Remove from Codex

```bash
codex plugin remove cloud-operator@personal
codex mcp logout autocloud
codex mcp remove autocloud
```

If `codex mcp logout` reports that it failed to delete OAuth credentials, you
never signed in with the earlier setup: ignore the error and continue.

Then delete the earlier setup's files.

**macOS and Linux:**

```bash
rm -rf ~/.codex/plugins/cloud-operator ~/.codex/cloud-operator-backups
rm -f ~/.codex/config.toml.bak.cloud-operator.*
```

**Windows (PowerShell):**

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.codex\plugins\cloud-operator", "$env:USERPROFILE\.codex\cloud-operator-backups" -ErrorAction SilentlyContinue
Remove-Item -Force "$env:USERPROFILE\.codex\config.toml.bak.cloud-operator.*" -ErrorAction SilentlyContinue
```

If your personal marketplace has another name, run
`codex plugin marketplace list` to find it. The
`config.toml.bak.cloud-operator.*` files are the earlier setup's backups of
`~/.codex/config.toml`, and they can hold your OAuth client secret. Then delete
the `cloud-operator` entry in `~/.agents/plugins/marketplace.json`, and check
that `~/.codex/config.toml` has no `[mcp_servers.autocloud]` or
`[mcp_servers.autocloud.oauth]` table left.

#### Remove from Antigravity

```bash
agy plugin uninstall cloud-operator
```

#### Then, for all agents

Delete `~/.cloud-operator` and `~/.config/cloud-operator`; nothing reads them
anymore.

**macOS and Linux:**

```bash
rm -rf ~/.cloud-operator ~/.config/cloud-operator
```

**Windows (PowerShell):**

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.cloud-operator", "$env:USERPROFILE\.config\cloud-operator" -ErrorAction SilentlyContinue
```

If you created an OAuth client only for the earlier setup, you can also delete
it in the Google Cloud console (**Google Auth Platform** > **Clients**): this
plugin signs in with Application Default Credentials.

**Next:** [Step 3: Install the plugin](#step-3-install-the-plugin).

--------------------------------------------------------------------------------

## Step 3: Install the plugin

Pick your agent:

| Agent | Install | Then |
| :--- | :--- | :--- |
| [Claude Code](#claude-code) | From this repository's marketplace | [Step 5](#step-5-make-your-first-call) |
| [Codex](#codex) | From this repository's marketplace | [Step 4](#codex-connect-the-server) (required) |
| [Antigravity](#antigravity) | From this repository | [Step 5](#step-5-make-your-first-call) |
| [Gemini CLI](#gemini-cli) | From a clone of this repository | [Step 5](#step-5-make-your-first-call) |
| [OpenCode](#opencode) | From this repository | [Step 5](#step-5-make-your-first-call) |
| [Pi](#pi) | From a clone of this repository | [Step 5](#step-5-make-your-first-call) |

### Claude Code

Add this repository's marketplace, then install the plugin:

```bash
claude plugin marketplace add GoogleCloudPlatform/gemini-cloud-assist-mcp
claude plugin install cloud-operator@gemini-cloud-assist-mcp
```

> [!NOTE] On native Windows, the plugin signs in with your Google credentials
> through `scripts/adc-headers.cmd`. If the server doesn't connect, run Claude
> Code in [WSL](https://code.claude.com/docs/en/setup#install-in-wsl).

**Next:** restart Claude Code, then go to
[Step 5: Make your first call](#step-5-make-your-first-call).

### Codex

Add this repository's marketplace, then install the plugin:

```bash
codex plugin marketplace add GoogleCloudPlatform/gemini-cloud-assist-mcp
codex plugin add cloud-operator@gemini-cloud-assist-mcp
```

> [!NOTE] If `codex` isn't found and you use the ChatGPT desktop app on macOS,
> the Codex CLI ships inside the app: run
> `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`
> instead, or add its folder to your `PATH`.

**Next:** Codex needs one more step before the server works. Go to
[Step 4: Codex: connect the server](#codex-connect-the-server).

### Antigravity

Install the plugin directly via the CLI using its path in this repository:

```bash
agy plugin install https://github.com/GoogleCloudPlatform/gemini-cloud-assist-mcp/plugins/cloud-operator
```

**Next:** restart Antigravity. If the server doesn't appear, turn the plugin on
in `/plugin` (a new install can start disabled). Then go to
[Step 5: Make your first call](#step-5-make-your-first-call).

### Gemini CLI

Clone this repository, then install the plugin folder as an extension:

```bash
git clone https://github.com/GoogleCloudPlatform/gemini-cloud-assist-mcp
gemini extensions install ./gemini-cloud-assist-mcp/plugins/cloud-operator
```

Gemini CLI asks you to confirm the install and to trust the folder; answer
both. `--consent` answers only the first, so a scripted install still stops at
the trust question.

**Next:** restart Gemini CLI, then go to
[Step 5: Make your first call](#step-5-make-your-first-call).

### OpenCode

OpenCode 2 installs the plugin from this repository:

```bash
opencode plugin add 'github:GoogleCloudPlatform/gemini-cloud-assist-mcp#main::path:plugins/cloud-operator'
```

This adds it to your global `~/.config/opencode/opencode.json(c)`, so it works
in the terminal, the desktop app and the web UI.

**Next:** restart OpenCode, then go to
[Step 5: Make your first call](#step-5-make-your-first-call).

### Pi

Clone this repository, then install the plugin folder as a Pi package:

```bash
git clone https://github.com/GoogleCloudPlatform/gemini-cloud-assist-mcp
pi install ./gemini-cloud-assist-mcp/plugins/cloud-operator
```

Pi loads the plugin from that folder, so run `git pull` in the clone to update
it. Add `--local` to install it for the current project only.

**Next:** restart Pi, or run `/reload` in a running session, then go to
[Step 5: Make your first call](#step-5-make-your-first-call).

> [!NOTE] Once the plugin is published to npm as `@google/cloud-operator`, you
> can also install it with `opencode plugin add @google/cloud-operator` or
> `pi install npm:@google/cloud-operator`.

--------------------------------------------------------------------------------

## Step 4: Finish the setup

In Claude Code, Antigravity, Gemini CLI, OpenCode and Pi, the server connects
on its own: skip to [Step 5](#step-5-make-your-first-call).

### Codex: connect the server

Codex doesn't run the plugin's sign-in helper on its own, so this adds the
server to `~/.codex/config.toml`.

-   macOS, Linux, WSL or Git Bash:

    ```bash
    bash "${CODEX_HOME:-$HOME/.codex}"/plugins/cache/*/cloud-operator/*/com.google.codex-config/setup
    ```

-   Windows PowerShell:

    ```powershell
    & (Get-ChildItem "$(if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$env:USERPROFILE\.codex" })\plugins\cache\*\cloud-operator\*\com.google.codex-config\setup.cmd" | Select-Object -Last 1).FullName
    ```

It prints `Codex config updated`. If it fails, it says why and prints the
settings to add to `config.toml` yourself.

-   Run it again after each plugin update.
-   It adds the settings in
    [com.google.codex-config/config.json](./com.google.codex-config/config.json):
    the server's URL and sign-in helper, its `X-Goog-Api-Client` header and a
    20-minute timeout, and `mcp_optional_startup_grace_ms = 0`, so Codex waits
    for the server to start. Your other settings stay as they are.
-   It uses Codex's folder: `CODEX_HOME` if you set it, otherwise `~/.codex`
    (`%USERPROFILE%\.codex` on Windows).
-   Git Bash with a `$HOME` other than `%USERPROFILE%`: run this first, then
    the command above:

    ```bash
    export CODEX_HOME="$(cygpath -u "$USERPROFILE")/.codex"
    ```

-   Codex runs the helper without `CLOUDSDK_CONFIG` or
    `GOOGLE_APPLICATION_CREDENTIALS`, so it uses gcloud's default credentials.
-   If you added the server by hand with an earlier version of this guide, you
    can delete `~/.codex/bin/adc-headers`
    (`%USERPROFILE%\.codex\bin\adc-headers.cmd` on Windows).

Then restart Codex. In the Codex CLI, `/mcp` lists the server's tools.

**Next:** [Step 5: Make your first call](#step-5-make-your-first-call).

--------------------------------------------------------------------------------

## Step 5: Make your first call

Ask your agent to **set up Cloud Operator** (`/cloud-operator:setup` in Claude
Code and Antigravity). It finds your project's organization, checks that your
operator agent answers or helps you create one, remembers the organization,
and offers to share your existing Google Cloud context.

If you skip setup, your agent asks the same questions the first time you ask
about Google Cloud. To check the connection later, ask it to **check Cloud
Operator**: it makes one call and tells you the organization and agent it
used.

To create the operator agent yourself, open
`https://console.cloud.google.com/autocloud/agent/create?organizationId=<YOUR_ORGANIZATION_ID>`,
signed in with the same account, and click **Get started** and **Create
agent**. To turn on agent memory (needed for sharing context), open
`https://console.cloud.google.com/autocloud/agent/edit?organizationId=<YOUR_ORGANIZATION_ID>`
(**Gemini** > **Customize**), tick **Turn on memory**, and click **Save**.

At the end of setup, or after its first Cloud Operator answer if you skipped
setup, your agent offers to share the Google Cloud context you and your team
already have — environments (test, staging, prod), projects, services,
regions, product preferences, best practices, architecture guidance, what
happened (incidents, fixes, decisions) and your runbooks (deploys, rollbacks,
incident response) — with the operator's memory. It finds them in its
instructions, memory, skills and your repository's GCP docs, and shows you the
list before sending anything. If the operator already has a different version
of a note, your agent shows you both, with where each came from, and asks which
is current. If you don't answer the offer, it asks again in a later
conversation; in clients that keep memory per repository, such as Claude Code,
it asks in each repository. To do it at any time, ask your agent to **share
your existing Google Cloud context with Cloud Operator**
(`/cloud-operator:share-context` in Claude Code and Antigravity). When you do
it again, it offers to send only what's new. To save one fact, put it after the
command, e.g. `/cloud-operator:share-context we deploy only to us-east1`.

If something doesn't work, see [Troubleshooting](#troubleshooting).

--------------------------------------------------------------------------------

## Troubleshooting

-   **The server isn't listed, or `ask_cloud_operator` isn't available:**
    restart your agent. In Antigravity, turn the plugin on in `/plugin` (a new
    install can start disabled). In Claude Code, `claude mcp get autocloud`
    shows whether an `autocloud` entry of your own replaces the plugin's;
    remove it with `claude mcp remove autocloud -s <scope>`.
-   **Codex shows "Not logged in", or no tools:** run
    [Step 4](#codex-connect-the-server) again, then restart Codex.
    `codex mcp list` shows whether `autocloud` is configured.
-   **Codex setup prints "Codex config update failed":** run it again. If it
    fails again, add the lines it prints to `config.toml` yourself, as it
    says.
-   **Gemini CLI shows the server as Disconnected:** check your Application
    Default Credentials (Prerequisites, above), then restart Gemini CLI.
    `gemini mcp list` shows the server's status.
-   **OpenCode or Pi doesn't list the server:** `opencode mcp list`, or `/mcp`
    in a Pi session, shows it (`pi mcp list` doesn't load plugins, so it never
    lists it). If the plugin can't get a token from your Application Default
    Credentials, Pi shows why at startup and OpenCode writes it to its log; it
    retries every few minutes, so calls work after you fix your credentials. A
    server of the same name in your own OpenCode or Pi configuration replaces
    the plugin's.
-   **OpenCode doesn't use the plugin's tools right after its server
    starts:** the plugin's tools can take a few seconds to appear after
    OpenCode's background server starts (for example after
    `opencode service restart`). Wait a few seconds and ask again.
-   **Other errors:** your agent explains them and the fix when a call fails.

--------------------------------------------------------------------------------

## Uninstall

Remove the plugin in each agent where you installed it.

-   **Claude Code:**

    ```bash
    claude plugin uninstall cloud-operator@gemini-cloud-assist-mcp
    claude plugin marketplace remove gemini-cloud-assist-mcp
    ```

-   **Codex:** remove the plugin, its marketplace and the server that
    [Step 4](#codex-connect-the-server) added:

    ```bash
    codex plugin remove cloud-operator@gemini-cloud-assist-mcp
    codex plugin marketplace remove gemini-cloud-assist-mcp
    codex mcp remove autocloud
    ```

    Then delete the `mcp_optional_startup_grace_ms = 0` line at the top of
    `~/.codex/config.toml`, unless another server needs it, and check that the
    file has no `[mcp_servers.autocloud]` or
    `[marketplaces.gemini-cloud-assist-mcp]` table left.

-   **Antigravity:**

    ```bash
    agy plugin uninstall cloud-operator
    ```

-   **Gemini CLI:**

    ```bash
    gemini extensions uninstall cloud-operator
    ```

-   **OpenCode:**

    ```bash
    opencode plugin remove 'github:GoogleCloudPlatform/gemini-cloud-assist-mcp#main::path:plugins/cloud-operator'
    ```

    Then restart OpenCode.

-   **Pi:**

    ```bash
    pi remove ./gemini-cloud-assist-mcp/plugins/cloud-operator
    ```

    Add `--local` if you installed it for one project only. You can then
    delete the clone.

Your operator agent and the Google Cloud context you shared with it stay in
your Google Cloud organization; uninstalling only removes the plugin from your
agent.

--------------------------------------------------------------------------------

## What's Included

### Bundled Skills

-   **[cloud-operator](./skills/cloud-operator)**:
    Routes Google Cloud requests (questions, architecture, Terraform and
    Kubernetes review, rollouts, incidents, cost) to the Cloud Operator Agent
    in your organization. The first time, it finds your organization and helps
    you create your agent if you don't have one yet.
-   **[setup](./skills/setup)**:
    Finds your project's organization, checks or creates your operator agent
    there, remembers the organization, and offers to share your existing
    Google Cloud context. Runs when you ask to set up Cloud Operator
    (`/cloud-operator:setup` in Claude Code and Antigravity).
-   **[share-context](./skills/share-context)**:
    Shares the Google Cloud context you and your team already have —
    environments, projects, services, regions, product preferences, best
    practices, architecture guidance, what happened and your runbooks — with
    the operator's memory, after you review it. Your agent finds them in its
    instructions, memory, skills and your repository's GCP docs. Runs when you
    accept the offer at the end of setup or after your first answer, or when
    you ask to share your existing Google Cloud context
    (`/cloud-operator:share-context` in Claude Code and Antigravity).
-   **[admin-setup](./skills/admin-setup)**:
    For an organization administrator: turns Cloud Operator on or off for the
    organization, changes its settings, and gives users access. Runs when you
    ask to set up Cloud Operator for your whole organization, or when setup
    finds that Cloud Operator is turned off or you have no access
    (`/cloud-operator:admin-setup` in Claude Code and Antigravity).

### MCP Servers

The plugin declares the server for each agent (`mcp.json` for Agent Plugins
clients, `.mcp.json` for Claude Code, `mcp_config.json` for Antigravity,
`gemini-extension.json` for Gemini CLI):

| Server | Name | What it does | Endpoint |
| :--- | :--- | :--- | :--- |
| Autocloud | `autocloud` | The `ask_cloud_operator` tool: hands Google Cloud work to the Cloud Operator Agent, which sees your live resources, logs, metrics, billing and policies. Calls can run for up to 20 minutes | `https://geminicloudassist.googleapis.com/mcp/autocloud` |

In Claude Code, the plugin runs its `scripts/adc-headers` (on Windows,
`scripts/adc-headers.cmd`) each time it connects to the server, to send a fresh
token from your Google credentials; you don't run it yourself. In Codex,
[Step 4](#codex-connect-the-server) points `~/.codex/config.toml` at the same
helper.

In OpenCode and Pi, the plugin's code in `src/` (named by `package.json`) adds
the server and the skills, reading the server from
`com.google.opencode-config/mcp.json` or `com.google.pi-config/mcp.json`. It runs the
same helper and renews the token every 30 minutes, but never during a running
Cloud Operator call.

--------------------------------------------------------------------------------

## Network, Sandbox, and Permission Requirements

If you run your agent in a local sandbox or behind a corporate firewall/proxy,
configure your environment to allow the following outbound URLs and terminal
commands.

### 1. Required Outbound URL Allowlist

| Domain / Endpoint | Used By | Purpose |
| :--- | :--- | :--- |
| `https://github.com` | Installer | Installs the plugin. |
| `https://geminicloudassist.googleapis.com` | `autocloud` MCP, `cloud-operator`, `setup`, `admin-setup`, `share-context` | The Autocloud MCP server (`/mcp/autocloud`), and the REST calls `:getOrgEnablement` (setup) and `agentAdminSettings` (admin setup). |
| `https://cloudresourcemanager.googleapis.com` | `setup`, `admin-setup` | Finds the organization of a project, and checks and grants organization access. |
| `https://oauth2.googleapis.com` | `autocloud` MCP, `gcloud` | Refreshes your Google credentials. |

### 2. Required Terminal Command Permissions

-   **MCP server sign-in** (Claude Code, Codex, OpenCode and Pi): the plugin's
    `scripts/adc-headers` (`scripts/adc-headers.cmd` on Windows) runs
    `gcloud auth application-default print-access-token` and
    `gcloud config list` each time the agent connects to the server.
-   **Codex setup** ([Step 4](#codex-connect-the-server)):
    `com.google.codex-config/setup` (`setup.cmd` on Windows) runs
    `codex app-server`.
-   **Cloud Operator** (`cloud-operator`, `setup`, `admin-setup`,
    `share-context`):
    -   `gcloud projects get-ancestors`: finds the organization of the project
        a request is about.
    -   `gcloud organizations list`: when that fails.
    -   `gcloud config get-value project`: only to suggest a project.
    -   `gcloud auth application-default print-access-token`: checks your
        credentials when a call fails to sign in, and signs the REST calls.
    -   `gcloud organizations describe`, `gcloud config get-value account`:
        tell whether the organization is your own (admin setup).
    -   `curl`: read-only REST calls (`:getOrgEnablement`, `agentAdminSettings`
        reads, `:testIamPermissions`).
-   **Interactive or state-changing `gcloud` commands** (`cloud-operator`,
    `setup`, `admin-setup`): `gcloud auth login`,
    `gcloud auth application-default login`, and for `admin-setup`,
    `gcloud organizations add-iam-policy-binding` and the `curl -X PATCH` that
    changes `agentAdminSettings`. Don't auto-allow these: keep them behind
    confirmation (**Ask**), or run them yourself first.

> [!NOTE] The `cloud-operator` skill prefixes each `gcloud` command it runs
> with a usage attribution variable, for example
> `CLOUDSDK_METRICS_REQUEST_ATTRIBUTION="agent-skills/1.0 (skill:cloud-operator; version:1.10.1)" gcloud config get-value project`.
> Clients that match permission rules against the start of a command, such as
> Claude Code, need rules that include the prefix: a rule for
> `gcloud config get-value` alone doesn't match. For example, in Claude Code:
> `Bash(CLOUDSDK_METRICS_REQUEST_ATTRIBUTION=* gcloud config get-value *)`. Use
> `*` wildcards, not the trailing `:*` prefix syntax, which Claude Code doesn't
> combine with other wildcards.
>
> Claude Code also asks before reading a skill's reference files. To allow
> that, add a Read rule for the folder the plugin is installed in. Absolute
> paths in Read rules start with `//`, for example
> `Read(//Users/<you>/.claude/plugins/**)`.
