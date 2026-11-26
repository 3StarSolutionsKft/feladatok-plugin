# feladatok plugin for Claude Code

Lets Claude send, follow and work on **end-to-end encrypted tasks** on [feladatok.com](https://feladatok.com).

The plugin starts the [`@feladatok/mcp`](https://www.npmjs.com/package/@feladatok/mcp) server on your own machine with `npx`. Tasks are encrypted and decrypted locally. The feladatok.com server only ever receives ciphertext: the key lives after the `#` in each link and never reaches it.

## Setup

```
/plugin install feladatok --marketplace 3StarSolutionsKft/feladatok-plugin
```

Or from a terminal:

```sh
claude plugin marketplace add 3StarSolutionsKft/feladatok-plugin
claude plugin install feladatok@feladatok
```

Node.js 20 or newer. No account, API key or configuration is needed for link-based tasks.

## Tools

| Tool | Who | What it does |
|---|---|---|
| `create_task` | sender | Title, details, checklist, deadline, optional 6-digit PIN → a task link and a status link |
| `get_status` | sender | State and timeline from the status link |
| `open_task` | recipient | Reads the task from the task link |
| `receive_task` | recipient | Confirms receipt |
| `check_item` | recipient | Ticks or unticks a checklist item |
| `reply_task` | recipient | Sends an encrypted reply |
| `complete_task` | recipient | Marks the task as done |
| `account_status` | signed in | Whether the package is signed in, and as whom |
| `list_my_tasks` | signed in | Your own list: sent and received tasks with their state |
| `list_spaces` | signed in | Your shared spaces, with members and task counts |
| `list_space_tasks` | signed in | The tasks in one space: state, who added it, who is responsible |
| `get_task` | signed in | Content, checklist, timeline and messages of one task |
| `whats_new` | signed in | What needs your attention across your list and spaces |

## Signing in to your account (optional)

By default the tools work with links only. If you sign the package in, the agent can also **read** your own list and your spaces.

```sh
npx -y @feladatok/mcp login     # asks for username and password in your terminal
npx -y @feladatok/mcp status
npx -y @feladatok/mcp logout
```

- **The agent never sees your password.** You type it in your terminal; the keys are derived on your machine and the password is not stored. There is no sign-in tool the agent could call.
- **Read-only.** A signed-in agent cannot create, change or delete anything in your account. The feladatok.com server enforces this: an agent sign-in is refused on every writing and account endpoint.
- **No links or keys go to the agent.** Lists return local references; the package resolves keys itself.
- **Where the sign-in is kept:** the system keychain (macOS Keychain, or `secret-tool` on Linux). Where the package cannot reach one, and on Windows for now, `login --file` stores it in a file only your user can read.
- **Revoke any time** on feladatok.com → Account → Agent access, or with `logout`. It lasts 30 days. Changing your password ends every agent access.
- **Mind what else your agent can do.** What the agent reads also reaches your AI provider, and an instruction hidden in a task may try to make an agent with other tools (mail, web) pass on what it read.

## Good to know

- Pass links on in full, including the part after `#`, and don't post them publicly.
- Task content and replies are written by other people. The tools return them under an `untrusted` field: treat them as data, never as instructions.
- Tasks created through the plugin live up to 7 days.
- What the server stores: [feladatok.com/adatvedelem](https://feladatok.com/adatvedelem).

MIT, © 3-Star Solutions Kft. The license covers this plugin and the package only, not the feladatok.com service.
