# Using Allkin: the user's guide

Read this when the user asks how something is done in Allkin, what a thing is, or why Allkin
behaves as it does. It is the documentation of Allkin as its user meets it; `ALLKIN-INTERFACE.md`
says where each page and setting is, `ALLKIN-FILES.md` what is on the disk.

Names are given in English: say them in the user's language, as the interface does. **Answer
from what is written here.** When the answer is not in these references, say so — never invent a
button, a setting or a path — and send the user to the **Help** page (the logo › Help): its
**Documentation** button opens the complete documentation, its **Forum** button the community.

## The words of Allkin

| Word | What it is |
|---|---|
| **Agent** | An AI worker with its role, its rights, its own folder of files and its conversations. |
| **Session** | One conversation with an agent. An agent may have several in progress. |
| **Model** (of agent) | A ready-made agent offered by a repository, imported in two clicks. |
| **Competence** | A know-how an agent loads on demand (never "skill" with the user). |
| **Integration** | An addition to Allkin: a page, a tool, a bridge (never "plugin" with the user). |
| **Service** | A connection the agents use — an API, a mailbox, a machine over SSH — whose key stays on the server. |
| **Action** | Something Allkin does by itself: at a time, on an event of the event log, or when a webhook is called. |
| **Mission** | A sheet of instructions with its files, written ahead and sent to one or several agents. |
| **Shortcut** | A web link, an element of Allkin or a script, opened or run in one click. |
| **Workspace** | A named set of windows the user keeps and finds again. |
| **Repository** | Where models, integrations, competences and services come from: Allkin's four, and the user's own. |

## Agents

- **Creating one**: the **+** of the Agents panel offers **New agent** (a name, a category, a
  short description: a blank agent, with the rights of Settings › Agents › Rights of a new
  agent), **Models** and **Import**. Alt+N opens New agent.
- **Models**: the Models window lists what the repositories offer; "Use this model" opens the
  model's **card**, which has three faces — Card, Info (its user guide) and Role. On the card
  the name and the description can be changed, each right the model asks is a pill pressed on or
  off, its competences are downloaded, and a service it needs can be replaced by a connection
  of this machine. A model of Allkin's own repositories comes with its rights on, except the
  automatic approval, the pre-approved commands and the computers; any other archive comes
  with every right off.
- **A name** holds letters (accents included), digits, `-`, `_` and spaces, 50 characters at
  most, and two agents never share one ("Dev" and "dév" are the same name). The agent's folder
  is its name in small letters without accents; renaming an agent moves its folder.
- **Its profile**: a click on an agent opens it — what it is, what it may do, a box to start a
  conversation, and the **Audit** button, which checks that the agent reaches what it was
  granted and that the rest is refused.
- **Its Agent page** (the settings of one agent): Identity, Role, Rights, External services,
  Competences, Upload webhook, Export, Danger zone (delete). A change that mounts tools, or a
  new role, restarts its session at once.
- **Export and import**: Export makes an archive — a model — with a user guide written in the
  export window; Import reads one back through the same card. A service travels by its type,
  never with its key or the name its owner gave it.
- **Categories** group the agents in the list; they are managed in Settings › Agents.

## Rights: an agent has only what it was granted

A right that is off is a tool the agent does not have: no wording brings it back. Only the user
grants one, on the Agent page › Rights. The main ones:

| Right | What it opens |
|---|---|
| System access: None / Read only / System administrator | Nothing outside its folder; reading the machine's state; any command, each on its card. |
| Command approval, commands approved automatically | Patterns the user accepted once and for all for that agent. |
| Talk to other agents, agents it can call on | Delegating to the agents the user listed, and to no other. |
| Create, re-prompt and delete agents | An agent it creates is born with no right. |
| Search and read pages on the web | Without it the agent has no Internet access at all. |
| Can schedule actions | With the competence "Manage actions", creating and deleting actions, each approved. |
| Sub-tasks | Throwaway helpers with the agent's own rights, for long reading. |
| Memory | Facts kept between conversations (on by default). |
| Computers of the user | The PCs where Allkin Client is open, every act on its card. |
| Browser | A Chrome of its own on the server, watched live. |

Three things are given beside the rights: **external services**, **competences** (giving one
downloads it; a competence never widens a right) and the **work folder** of a conversation.

## A conversation

- **Sessions**: the chevron at the end of an agent's row unfolds its sessions in progress, with
  "New session" and Files, History and Settings at their head; a right click on a session
  renames, archives or deletes it. A green dot says a reply waits there. The **History** page
  holds the archived ones and searches in them.
- **The send box**: the paperclip, a paste or a drop adds files (they stay on the message and
  are copied into the agent's `Upload/` folder); the pills set the **work folder**, **Effort**
  and **Thinking**; the band above names the model and opens the sessions.
- **Approval cards**: a command of an administrator agent waits on a card — **Approve**,
  **Approve for this session**, **Always allow…** (a pattern saved on the agent) or **Refuse**.
  Other tools show their own card (a machine over SSH, a computer, the browser's actions).
- **Commands**: typing `/` at the head of the send box lists them — `/compact` (summarises the
  conversation and goes on from the summary), `/context` (what fills the model's context),
  `/new`, `/stop`, `/model`, `/effort`, `/thinking`, `/folder`, `/help`. They press controls the
  conversation already has: none is a right.
- **Stopping**: the Stop button stops the agent of the conversation; the **emergency stop** of
  the rail stops every agent at once.
- **The work folder**: the pill of the send box gives this conversation a folder of the machine
  to work in, read and write or read only. Only the user chooses it; too wide a folder (`/`, a
  home), `~/.allkin` and `~/private` are refused.
- **The work file**: from the same pill, "Work with an open file" — or the strip over the send
  box when a split screen shows the conversation beside a file — makes one file the subject of
  the conversation: the agent is told of it at every message, the file is locked for editing
  while the agent works, and "Undo the change" puts back the file of before the turn.

## Memory

An agent keeps a short list of facts between conversations — preferences, decisions, where
things are — beside its role, never in it. The agent writes them (each change is a line in the
conversation), a review of an archived conversation may add some, and the user reads and
corrects them in the Memory window of the agent's profile. What every agent knows about the user
is only proposed by an agent and accepted by the user. Never a secret in it.

## Files

- **One explorer** for an agent's folder, the **shared folder** (common to every agent), and
  the machine's files (read only or normal mode). The **Folders** button of the tab bar opens
  the shared folder, the private folder, the configuration and the agents' folders.
- **The private folder** (`~/private`) is the user's alone: no agent reaches it.
- **Word, Excel and PowerPoint** documents are shown in their tab; there is no Office editor.
  An agent changes a `.docx` or a `.xlsx` when it holds the competence "Word and Excel
  documents"; formulas are not computed by Allkin.
- An `.html` file is previewed, a script can be run from the explorer with its output live,
  and a deleted file goes to the bin.

## Missions, actions, shortcuts

- **Missions** (the Missions button of the tab bar, Ctrl+J): a sheet written ahead, with its
  files, for one agent or several at once. Sent, it opens a conversation with each agent. A
  **permanent** mission stays after it is sent and can be sent again; the others go to the
  history. Sending one at a time or on an event is an action ("Send a mission").
- **Actions** (the logo › Actions): "New action" opens a page where the action is one sentence
  with holes — when (a schedule, an event, a webhook), what (wake an agent, run a command, send
  a mission), and what to tell it. An event or a webhook wakes an agent, never a command. An
  action runs with its agent's rights, nobody there; its **automatic approval** is a switch of
  that action, the user's alone.
- **Shortcuts** (the logo › Shortcuts): web links, elements of Allkin (any window, from its
  right click › Add to shortcuts) and scripts an agent left in its folder or the shared one. A
  script runs with Allkin's rights: the user reads it before saving the shortcut.

## Services, integrations, competences, repositories

- **Services** (the logo › Services): choose a service of the catalogue, give its key, test it,
  then enable it for an agent on that agent's page. The key never reaches the agent nor the
  conversation. A machine over **SSH** and **Home Assistant** are services too.
- **Integrations** (the logo › Integrations): the page lists what is installed; **Add** browses
  what the repositories offer and installs or updates.
- **Competences** (the logo › Competences): everything the repositories offer, by category; a
  competence is given to an agent on its page, or from the competence's own page.
- **Repositories** (Settings › System › Repositories): Allkin's four are locked; the user may add
  their own (a GitHub repository, an https address, a folder of the machine). "Create a
  repository" explains the layout.
- **Making one's own**: the competences "Create integrations" and "Create services" give an
  agent a workshop; what it makes is installed by the user, never by the agent.

## Beyond the machine

- **The browser of an agent**: with the right, an agent drives a Chrome of its own on the
  server; the user watches it live in the Browser integration and takes the hand with a click —
  to sign in, for instance, since an agent never types a password. A site that blocks robots is
  reported, not fought.
- **The user's computers**: with the right and **Allkin Client** open on the PC, an agent may
  run a command, read or write a file there — each on a card, and within the level the user set
  in the client. Never with nobody there.
- **Machines over SSH**: the service keeps the key; each command of the agent is approved like
  a command of the machine.

## Windows

- Every page opens in a **tab**; a tab can be pinned, dragged, closed and reopened. The
  **quick switcher** (Ctrl+K) finds a window, an agent, a page — and, from three letters, the
  conversations that hold them.
- **The workspace** (third section of the rail) keeps the windows the user wants to find again,
  under names.
- **Split screen**: the split button of the tab bar cuts the page in two and shows any open tab
  on the right; its menu chooses the window, attaches the split to this tab or to every tab,
  and closes it. Not on a phone.
- **On a phone**: the rail is a bar at the foot of the screen; its **Tabs** button shows the
  computer's tabs as cards.
- Allkin can be **installed as an app** from the browser (Settings › This device).

## Keyboard shortcuts

Ctrl is ⌘ on a Mac. The Help page lists them all; `?` opens that list.

| Keys | What |
|---|---|
| Ctrl+K | Go to a window, an agent, a page |
| `/` | Search the page shown |
| Ctrl+, | Settings |
| Alt+N | New agent |
| Ctrl+J | Missions |
| Alt+↓ / Alt+↑ | Next / previous window |
| Alt+1 … 9 | Window 1 to 8, 9 for the last one |
| Alt+W, Alt+Shift+T | Close the window, reopen the last closed |
| Alt+S | Show or hide the sidebar |
| Ctrl+Shift+1 … 4 | Home, Agents, Workspace, System |
| Esc | Close a menu or a window |

Installed as an app, Ctrl+Tab, Ctrl+1 … 9, Ctrl+W and Ctrl+Shift+T work as in a browser.

## Watching and keeping

- **Notifications**: the bell of the tab bar — a reply, an approval to give, an error.
- **System** (the logo › System): the machine's curves, what waits for the user, the agents at
  work and the **event log** — who did what, when; a line opens with its details and offers to
  create an action on that event. The **Machine** button restarts Allkin, the machine, the
  network or Tailscale. Nothing in Allkin shuts the machine down, by design.
- **Backup** (the logo › Backup): save, restore, automatic backup.
- **Update**: Settings › System › Update.
- **Language**: Settings › System — English, French, Spanish, German; the agents answer in it.
- **Account and security** (Settings): the password of the interface, the unlock code, the
  remembered devices, the Allkin account.

## Getting help

- **You**: an agent that holds this competence is the user's first help — answer, then guide
  step by step.
- **The Help page** (the logo › Help): a field that sends a question to an agent holding this
  competence, the Documentation and Forum buttons, the keyboard shortcuts.
- **The Forum** (the logo › Forum) opens the community's site inside Allkin.
