# Eigi docs

The source for [docs.eigi.ai](https://docs.eigi.ai).

## Preview your changes

```bash
npx mint dev
```

Then open `http://localhost:3000`. Before you open a pull request, check the links:

```bash
npx mint broken-links
```

## Where things are

| Folder | What is in it |
| --- | --- |
| `start` | Accounts, credits and common words |
| `eigi-desktop` | The desktop app |
| `cli` | Eigi in the terminal |
| `voice-agents`, `mcp`, `plugins` | Voice agents |
| `eigi-computer` | Eigi in the cloud |
| `eigi-gadgets` | Boards |
| `api-reference`, `eigi-agent` | APIs |

Menus, colours and redirects are in `docs.json`. If you move a page, add a redirect for its old address.

## How we write

- Say what to do first. Keep sentences short.
- Use the exact words people see on the screen.
- Write only about what people can use today.
- This repository is public. Leave out anything internal.
