---
title: API keys | Letta Code Documentation
description: Set permissions and agent access for Letta Cloud API keys
applies_to:
  backends:
    - cloud
  interfaces:
    - web
    - desktop
    - cli
    - sdk
---

Use a **Personal** key for scripts that should follow your account’s access. Use a **Service key** for an application or automation that needs its own permissions. Each key belongs to a project.

## Create a key

1. Open [Preferences → API keys](https://chat.letta.com/preferences/api-keys) in the Letta web app and select **Create API key**.

2. Name the key, check the project, and set **Expiration**. The Visual form defaults to **30 days**. You can also choose **1 hour**, **1 day**, **1 week**, **Custom** (a future local date and time), or **Never**.

3. Choose the key type if prompted.

   - **User scoped** (Personal) inherits the selected project member’s current permissions and resource access. If you manage all Personal keys, select the member under **User**. Otherwise the key acts as you.
   - **Service key** acts as a separate service account. Choose a [role and agent access](#service-key-access).

4. Select **Create API key**. Copy or download the value before closing the dialog and store it in a secret manager. Letta hashes the key and shows the full value only once.

Set `LETTA_API_KEY` for the [Agent SDK](/agent-sdk/quickstart/index.md) or [Letta Code CLI](/reference/settings/index.md). For HTTP requests to `https://api.letta.com`, use the `Authorization: Bearer <LETTA_API_KEY>` header.

### Who can manage keys?

Your organization role determines which keys you can manage.

- **Editors** can manage their own Personal keys.
- **Admins** can manage all Personal and Service keys and view deleted keys.
- **Analysts** can’t manage keys.

If you reach the organization’s key limit, delete unused keys. Expired, deleted, and sandbox-generated keys don’t count toward the limit.

## Service key access

| Role             | What the key can do                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------------------- |
| Analyst          | View and message agents, **read and write memory**, and read shared repositories and the Dream workspace.  |
| Editor (default) | Everything in Analyst, plus create, edit, and delete agents, tools, and data. Computer access is off.      |
| Admin            | Everything in Editor, plus access computers and manage organization resources, members, keys, and billing. |
| Custom           | Choose individual permissions. Editing a preset switches to Custom. Review all checked permissions.        |

You can grant only permissions you hold. This check includes preset and implied permissions. If a preset includes unavailable permissions, choose **Custom**.

Under **Agent access**, choose which agents the key can act on.

- **All agents** (default) leaves the key without an allowlist. The usual ownership and sharing rules still apply.
- **Specific agents** limits the key to 1–100 agents in the project. Select agents you own, or any active agent in the project if you have `VIEW_ALL_AGENTS`.

The allowlist doesn’t narrow organization permissions such as billing.

## Configure a key in JSON

Start in **Visual** and switch to **JSON** to see the selected IDs and expiration. For example, to let a service read one agent without granting messaging or memory writes, substitute your project and agent IDs and choose a future expiration.

```
{
  "name": "Agent status dashboard",
  "projectId": "YOUR_PROJECT_ID",
  "apiKeyType": "global",
  "role": "custom",
  "permissions": ["READ_AGENT"],
  "agentIds": ["YOUR_AGENT_ID"],
  "expiresAt": "2030-01-01T00:00:00Z"
}
```

The web app’s `/api/api-keys` route requires a signed-in session. An API key alone can’t call it. The JSON editor rejects unknown fields.

| Field               | Rules                                                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `name`, `projectId` | Required strings. Use the project ID from the form.                                                                                    |
| `apiKeyType`        | `global` for Service or `user-scoped` for Personal. Defaults to Service if you can manage Service keys, otherwise Personal.            |
| `userId`            | Personal only. Required if you manage all Personal keys. Otherwise omit it. The user must belong to the organization and project.      |
| `role`              | Service only. Use `analyst`, `editor`, `admin`, or `custom`. Omit to infer `custom` when you supply `permissions`, otherwise `editor`. |
| `permissions`       | Required for Custom only. Supply at least one [permission name](#permission-reference). Omit for presets and Personal keys.            |
| `agentIds`          | Service only. Supply 1–100 nonempty agent IDs. Omit for all agents. An empty array is invalid.                                         |
| `expiresAt`         | Future ISO 8601 timestamp with `Z` or a UTC offset. Omitting this field or setting it to `null` means no expiration.                   |

## Inspect, rotate, or revoke a key

On the API keys page, select a Service key’s role in the **Permissions** column to inspect its permissions and agent IDs. Personal keys show **Inherited from user**.

You can’t edit a Service key’s permissions or agent access, or change a key’s expiration. To rotate a key, create a replacement, update and test the application, then choose **Delete API Key** on the old key. Deletion is permanent. If a key leaks, delete it immediately.

## Permission reference

Use these names in `permissions`. Each group lists the first preset that includes each permission. Editor includes Analyst, and Admin includes both. Custom can combine permissions across groups.

### Agents

- **Analyst** — `READ_AGENT`, `MESSAGE_AGENT`
- **Editor** — `CREATE_AGENT`, `UPDATE_AGENT`, `DELETE_AGENT`
- **Admin** — `ASSIGN_AGENT_OWNER`, `VIEW_ALL_AGENTS`, `MANAGE_ALL_AGENTS`, `MANAGE_ALL_CONVERSATIONS`

### Memory and shared repositories

Granting `ACCESS_SHARED_REPOSITORIES` also grants `READ_SHARED_REPOSITORIES`.

- **Analyst** — `READ_AGENT_MEMORY`, `WRITE_AGENT_MEMORY`, `READ_SHARED_REPOSITORIES`
- **Editor** — `ACCESS_SHARED_REPOSITORIES`
- **Admin** — `VIEW_ALL_AGENT_MEMORY`, `MANAGE_ALL_AGENT_MEMORY`

### Tools, sources and datasets

- **Editor** (tools) — `CREATE_TOOL`, `READ_TOOL`, `UPDATE_TOOL`, `DELETE_TOOL`
- **Editor** (sources) — `CREATE_DATA_SOURCE`, `READ_DATA_SOURCE`, `UPDATE_DATA_SOURCE`, `DELETE_DATA_SOURCE`
- **Editor** (datasets) — `CREATE_DATASETS`, `READ_DATASETS`, `UPDATE_DATASETS`, `DELETE_DATASETS`
- **Editor** (items) — `CREATE_DATASET_ITEM`, `READ_DATASET_ITEMS`, `UPDATE_DATASET_ITEM`, `DELETE_DATASET_ITEM`
- **Admin** — `VIEW_ALL_ARTIFACTS`, `MANAGE_ALL_ARTIFACTS`

### Computers

Service keys need `ACCESS_COMPUTERS` for [computer](/platform/computers/index.md) requests under `/v1/environments` and for the status WebSocket. `VIEW_ALL_COMPUTERS` alone is insufficient. Route permissions still apply. For example, listing computers also requires `READ_AGENT`.

- **Admin** — `ACCESS_COMPUTERS`, `VIEW_ALL_COMPUTERS`

### Connections and vault

Agent [Vault](/configuration/secrets/index.md) requests to list, set, or delete entries require `UPDATE_AGENT`. Ordinary Personal and Service keys cannot decrypt agent secrets, even with `ADMIN_VIEW_ALL_SECRETS` or `MANAGE_VAULT`.

- **Editor** — `CREATE_AGENT_CONNECTIONS`, `READ_AGENT_CONNECTIONS`, `DELETE_AGENT_CONNECTIONS`, `CONNECT_INTEGRATIONS`
- **Admin** — `VIEW_ALL_MCP_CONNECTIONS`, `ADMIN_VIEW_ALL_SECRETS`, `MANAGE_VAULT`, `VIEW_DREAM_CONNECTIONS`

### Projects, API keys and organization

- **Analyst** — `READ_DREAM_WORKSPACE`
- **Editor** — `READ_PROJECTS`, `CREATE_UPDATE_DELETE_PROJECTS`, `READ_TEMPLATES`, `CREATE_UPDATE_DELETE_TEMPLATES`, `RUN_DREAM`, `UPDATE_ORGANIZATION_ENVIRONMENT_VARIABLES`, `MANAGE_OWN_PERSONAL_API_KEYS`
- **Admin** — `MANAGE_ALL_PROJECTS`, `MANAGE_DREAM_WORKSPACE`
- **Admin** (keys) — `MANAGE_ALL_PERSONAL_API_KEYS`, `MANAGE_GLOBAL_API_KEYS`, `VIEW_DELETED_API_KEYS`
- **Admin** (organization) — `UPDATE_ORGANIZATION`, `UPDATE_USERS_IN_ORGANIZATION`, `MANAGE_BILLING`
