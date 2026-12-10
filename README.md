# DocHub skills

Agent skills for building **DocHub Public API integrations** with Claude Code, Cursor, Codex, and
other coding agents. The Claude Code, Cursor and Codex plugins in this repo also ship the official
remote DocHub MCP at `https://dochub.com/mcp`.

There are two kinds of skill here. **API skills** help your agent write code against the DocHub
Public API. **Account skills** tell your agent how to work in your own DocHub account through the
MCP: generate a PDF, fill form fields, send a document for signature, upload a file.

This repository is the **source of truth** for DocHub's public agent skills.

## What's in here

| Piece | What it does | Use it when |
|-------|--------------|-------------|
| **API skills** (`skills/`) | Short instructions that tell your agent which DocHub docs and OpenAPI files to read before writing code | You are **writing an integration**: your own app calls the DocHub Public API |
| **Account skills** (`skills/`) | Instructions for using the DocHub MCP tools in your account: generating a PDF, filling form fields, sending a document for signature, uploading a file. They need the MCP | You want the agent to **do something in DocHub now** |
| **Plugins** (Claude Code, Cursor, Codex) | Bundle all ten skills with the `dochub` MCP server. The MCP lets the agent act in **your** DocHub account (list documents, generate documents, fill fields, prepare and send sign requests) | You want the account skills, or both kinds in one install |

The API skills don't copy auth flows or endpoint parameters into the repo. They send the agent to
the live developer portal, so generated code follows the current API:

- Docs: https://dev.dochub.com/docs/
- Catalog of every docs page and API tag: https://dev.dochub.com/llms.txt
- Full OpenAPI spec: https://dev.dochub.com/api-reference/openapi.yaml

The account skills are the exception. They name MCP tools, parameters and result states, because
they carry the rules for using those tools safely: when to ask before sending, what to do when a
plan limit applies, how an upload finishes. The MCP server sends the same rules as its
instructions, but a client may cut those short ([Claude Code keeps the first 4,096
characters by default](https://code.claude.com/docs/en/mcp)), and DocHub's are longer than that. The skills
make sure the rules reach your agent. [TOOLS.md](TOOLS.md) lists the tool names they mention, so
the skills can be updated when a tool changes.

The MCP uses OAuth. This repo contains no API keys, and you never paste one into it.

## Requirements

- A DocHub account
- Node.js 22.20+ (only for the `npx skills` install)
- For your integration: a DocHub API key or OAuth app. See
  [Authentication](https://dev.dochub.com/docs/authentication) to choose one.

## Install the skills (any agent)

This uses the open-source [`skills`](https://www.npmjs.com/package/skills) installer. It installs
the **skills only**, not the MCP. For the MCP too, use a [plugin](#install-the-plugin-skills--mcp)
instead.

The four account skills (`dochub-generate-documents`, `dochub-fill-form-fields`,
`dochub-send-for-signature` and `dochub-upload-documents`) need the MCP, which this installer
doesn't set up. To use them, install a plugin, or add the `.mcp.json` snippet under
[Connect the MCP](#connect-the-mcp). Without the MCP they tell you it isn't connected and stop.

Run it from the root of the project where you'll build the integration:

```bash
npx skills add DocHubInc/dochub-skills
```

The installer asks **which agents to install for**. Make sure your agent is selected (for example
**Claude Code**). Files are saved to a shared `.agents/skills/` folder and then linked into each
selected agent's own folder. If your agent isn't selected, the skills sit on disk but your agent
never sees them.

To skip the picker, name the agent:

```bash
npx skills add DocHubInc/dochub-skills --agent claude-code -y
```

Other useful options:

| Option | Effect |
|--------|--------|
| `--agent claude-code cursor` | Install for several agents |
| `-g`, `--global` | Install for your user account (every project) instead of the current project |
| `--skill dochub-auth dochub-webhooks` | Install only some skills |
| `--copy` | Copy files instead of symlinking (useful if your setup doesn't follow symlinks) |
| `-y` | Skip confirmation prompts |

Where the skills end up for Claude Code:

| Scope | Folder |
|-------|--------|
| Project | `.claude/skills/dochub-*` (a symlink into `.agents/skills/`, or a copy) |
| Global (`-g`) | `~/.claude/skills/dochub-*` |

## Install the plugin (skills + MCP)

A plugin installs all ten skills and registers the `dochub` MCP server in one step. Plugins are
available for Claude Code, Cursor and Codex.

### Claude Code

Run inside Claude Code:

```text
/plugin marketplace add DocHubInc/dochub-skills
/plugin install dochub@dochub-skills
```

Restart Claude Code (or start a new session) so it picks them up.

### Cursor

```text
/add-plugin DocHubInc/dochub-skills
```

### Codex

```bash
codex plugin marketplace add DocHubInc/dochub-skills
```

```bash
codex plugin add dochub@dochub-skills
```

### Connect the MCP

The plugin registers a remote MCP server named `dochub` at `https://dochub.com/mcp`.

1. Open your agent's MCP panel. In Claude Code, run `/mcp`.
2. Select `dochub` and sign in to DocHub in the browser window that opens.
3. Once it shows as connected, ask the agent to act in your account, for example *"List my
   recent DocHub documents."*

You sign in with your own DocHub account through OAuth 2.1, with DocHub as the authorization
server. Sign-in happens on DocHub's pages, and the plugins never handle your DocHub password.

- **Claude Team and Enterprise:** an organization Owner may need to enable the DocHub connector
  for the organization before members can connect. Installing the plugin alone does not connect
  your account.
- **To disconnect,** remove the `dochub` server in your agent's MCP or connector settings. You can
  also revoke the authorization from your DocHub account's security settings.

To add the MCP **without** the plugin (for example after an `npx skills` install), add this to
your agent's MCP config. For Claude Code, that is `.mcp.json` in the project root:

```json
{
  "mcpServers": {
    "dochub": {
      "type": "http",
      "url": "https://dochub.com/mcp"
    }
  }
}
```

## Check that it worked

1. Start a **new** agent session. Most agents load skills only at startup.
2. Ask: *"Which DocHub skills do you have?"* The agent should list the `dochub-*` skills.
3. In Claude Code you can also type `/` and look for `dochub-*` entries.

If nothing shows up, see [Troubleshooting](#troubleshooting).

## What your agent can do in your account

With the MCP connected, your agent works with the documents, templates, form fields and sign
requests in your DocHub account on your behalf.

- **Generate documents.** Draft a PDF (a contract, agreement, invoice, lease, NDA, letter, receipt,
  or another document type) from a plain-language description. The finished PDF is saved to your
  DocHub account, and your agent can revise it in follow-up requests ("change the rate to $175",
  "add a signature line for the contractor").
- **Find and view documents.** Search your documents by title, labels, owner, dates, or template
  status, and open a document's details with a link and, in clients that display DocHub's cards,
  an inline PDF preview.
- **Fill form fields.** List a document's form fields and fill in text, date, and checkbox fields
  on documents you can edit.
- **Send documents for signature.** Create a sign request from a document or a template, assign
  form fields to each signer, adjust the title and invitation email, and send it. Your agent shows
  you the recipients and invitation first, and sending happens only after you confirm.
- **Track signatures.** Check who has viewed and signed, who is next in the signing order, and the
  status of past sign requests.
- **Upload files.** Add a file from your device to DocHub through an upload card shown in the
  conversation (in clients that display the card).

Example prompts:

- *"Generate a one-page consulting agreement between Acme LLC and Jane Smith, starting November 1,
  at $150 per hour."*
- *"Find my documents with 'lease' in the title."*
- *"Help me fill out the rental application form in my DocHub account."*
- *"Send the offer letter for signature to alex@example.com."*
- *"Who hasn't signed the NDA I sent last week?"*
- *"I want to upload a PDF from my computer to DocHub."*

### Plan limits and client support

- Some actions, such as document generation and uploads, are subject to the limits of your DocHub
  plan. When a plan limit applies, your agent relays DocHub's message along with an upgrade link.
- The upload card and the inline PDF preview appear in clients that display DocHub's cards (such
  as the Claude apps' chat). In clients that don't, such as Claude Code sessions, everything else
  works the same, and files can be uploaded at [dochub.com](https://dochub.com) instead.

## Skills

You don't call skills by name. The agent loads the right one from what you ask. The prompts below
are examples of requests that trigger each skill.

### API skills

For writing code against the DocHub Public API.

| Skill | Covers | Example prompt |
|-------|--------|----------------|
| `dochub-best-practices` | Entry point: picks which docs and OpenAPI to read; API key vs OAuth; when to use MCP instead of code | *"I want to add DocHub e-signing to our app. Where do I start?"* |
| `dochub-auth` | API key and OAuth 2.0 setup | *"Add DocHub OAuth login to this Express app."* |
| `dochub-documents` | Listing and managing documents and document roles, fetching PDF URLs | *"Write a helper that lists my DocHub documents and downloads the PDF."* |
| `dochub-sign-requests` | Creating, listing, bulk-sending, resending and voiding sign requests | *"Send a sign request from template X to a list of signers."* |
| `dochub-webhooks` | Webhook receivers, verification, events and endpoint management | *"Add a webhook endpoint that updates our DB when a document is signed."* |
| `dochub-docs` | Looking up any doc page or OpenAPI tag through `llms.txt` | *"What fields does the DocHub sign request response include?"* |

### Account skills (need the MCP)

For acting in your own DocHub account through the DocHub MCP tools.

| Skill | Covers | Example prompt |
|-------|--------|----------------|
| `dochub-generate-documents` | Drafting a new PDF and revising one generated earlier in the conversation | *"Generate a one-page consulting agreement with DocHub between Acme LLC and Jane Smith at $150 per hour."* |
| `dochub-fill-form-fields` | Filling in a document's text, date, and checkbox fields | *"Help me fill out the rental application form in my DocHub account."* |
| `dochub-send-for-signature` | Preparing a sign request, assigning signers and fields, sending once you approve, and checking who has signed | *"Send the offer letter in my DocHub account to alex@example.com for signature."* |
| `dochub-upload-documents` | Adding a file from your device to DocHub with the upload card | *"I want to upload a PDF from my computer to DocHub."* |

Each skill is a single `SKILL.md` in [`skills/`](skills/). Read them to see exactly what the agent
is told. [TOOLS.md](TOOLS.md) lists the MCP tool names the account skills refer to.

## Quick start

After installing, in a new agent session inside your project:

> Set up DocHub OAuth in this app, then add an endpoint that sends a sign request from a template
> and a webhook receiver that records when it's completed.

The agent should:

1. Read the auth docs and pick OAuth (`dochub-auth`).
2. Fetch the Sign Requests OpenAPI tag and write the client call (`dochub-sign-requests`).
3. Read the webhook receiving and events docs and write the receiver (`dochub-webhooks`).

Keep credentials in your app's own environment variables or secret manager. Never commit them.

## Updating and removing

**`npx skills`**

```bash
npx skills update
```

```bash
npx skills remove dochub-auth dochub-best-practices dochub-docs dochub-documents dochub-fill-form-fields dochub-generate-documents dochub-send-for-signature dochub-sign-requests dochub-upload-documents dochub-webhooks
```

If you installed with `-g`, remove them globally:

```bash
npx skills remove -g dochub-auth dochub-best-practices dochub-docs dochub-documents dochub-fill-form-fields dochub-generate-documents dochub-send-for-signature dochub-sign-requests dochub-upload-documents dochub-webhooks
```

Use `npx skills list` to see what's installed (add `-g` for global installs).

**Claude Code plugin**

Refresh the marketplace listing, then update the installed plugin:

```bash
claude plugin marketplace update dochub-skills
```

```bash
claude plugin update dochub@dochub-skills
```

Or, inside Claude Code, open `/plugin`, go to the **Installed** tab, select `dochub` and choose
**Update now**. Restart Claude Code to apply the update.

Use the `/plugin` menu to disable or uninstall `dochub`.

**Codex plugin**

Refresh the marketplace to pick up the latest version:

```bash
codex plugin marketplace upgrade dochub-skills
```

To remove the plugin:

```bash
codex plugin remove dochub@dochub-skills
```

To turn it off without removing it, type `/plugins` in a Codex session, select `dochub` and press
Space. See the [Codex CLI reference](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
for all plugin commands.

**Cursor plugin**

Open **Customize** in the Cursor sidebar to see and manage installed plugins, including `dochub`.
See [Cursor plugins](https://cursor.com/docs/plugins).

## Data flow and privacy

This section is about the MCP connection. The API skills only point your agent at DocHub's public
developer docs, and an integration you build with them calls the DocHub API with your own
credentials.

Everything your agent does in your DocHub account is served by DocHub's MCP server at
`https://dochub.com/mcp`. This repo contains no executable code: it holds plugin manifests, a
pointer to that server, skills (Markdown instructions that tell your agent how to use DocHub's
tools and docs), and documentation.

- **Where requests go.** When you ask your agent to work with your DocHub account, it sends each
  request to DocHub's hosted MCP server at `https://dochub.com/mcp`, and DocHub's API carries it
  out. Depending on what you ask, a request can include the details of a document to generate,
  form-field values, signer names and email addresses, and document identifiers. These requests go
  only to DocHub.
- **File uploads.** If you upload a file from your device, the upload card shown in the
  conversation sends it directly to DocHub's storage using an upload link issued by DocHub's
  server. The file does not pass through the model.
- **Authentication.** You sign in with your own DocHub account through OAuth 2.1, with DocHub as
  the authorization server. Sign-in happens on DocHub's pages, and the plugins never handle your
  DocHub password. This repo contains no API keys or tokens.
- **How DocHub handles your data.** What DocHub does with data after it receives it, including its
  use of service providers, is described in the
  [DocHub Privacy Notice](https://legal.dochub.com/privacy-notice). Use of DocHub is governed by
  the [Terms of Service](https://legal.dochub.com/terms).

## Troubleshooting

### Skills installed with `npx skills` don't appear in Claude Code

**Symptom:** `.agents/skills/dochub-*` exists and `skills-lock.json` lists the skills, but Claude
Code doesn't see them.

**Cause:** Claude Code reads `.claude/skills/`, not `.agents/skills/`. The installer only links
skills into the folders of the agents you selected, and Claude Code wasn't selected.

**Fix:** pick one:

- Re-run the install for Claude Code:

  ```bash
  npx skills add DocHubInc/dochub-skills --agent claude-code -y
  ```

- Or create the links yourself from the project root:

  ```bash
  mkdir -p .claude/skills && for s in .agents/skills/dochub-*; do ln -s "../../$s" ".claude/skills/$(basename "$s")"; done
  ```

- Or use the Claude Code plugin instead (see [Install the plugin](#claude-code)).

Then start a new Claude Code session.

### Skills are installed but the agent doesn't use them

- Start a new session. Skills added during a session usually aren't picked up.
- Mention DocHub explicitly in your request (*"using the DocHub Public API, ..."*).
- Check the install scope: a project install only applies when the agent is opened in that project.

### MCP doesn't connect or asks to sign in again

- Run `/mcp` (Claude Code) or open your agent's MCP settings and sign in to `dochub` again.
- Make sure you sign in to the DocHub account you want the agent to act in.

## Support and feedback

- For help with DocHub itself, visit the [DocHub Help Center](https://help.dochub.com/).
  Documentation is in the [knowledge base](https://help.dochub.com/knowledge-base).
- For a problem with these skills or plugins, open an issue on this repository.

## License

MIT. See [LICENSE](LICENSE).
