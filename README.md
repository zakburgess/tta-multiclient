# tta-multiclient

Multibox client for [Toontown: Anywhere](https://toontown.puffsco.com/play/).

Unofficial; not affiliated with Toontown: Anywhere.

Requirements: Windows 10 or 11.

## Usage

The bar along the top of the window is also its title bar. Its buttons act on the focused pane: the pane last clicked.

| Button | Action |
|---|---|
| Messages | Opens external toon messenger. |
| Add | Opens a new pane after the focused pane, up to 4. |
| Remove | Closes the focused pane. |
| Mirror | Marks the focused pane as a mirror target. |
| Keep awake | Keeps idle panes from being disconnected. |
| Highlight | Outlines the focused pane in amber and mirror targets in pink. |
| Settings | Opens the settings panel. |
| Speaker | Mutes, unmutes or adjusts volume for all panes. |

The arrow at the left end hides and shows the buttons.

Each pane has its own browser profile, so logins persist between sessions.

### Messages

External toon messenger with persistent chat history. A chat can be opened from a toon to anyone on their friends list.

- The Messages button turns amber while a chat has unread messages. While the buttons are hidden, the bar shows
  `Unread messages` instead.
- A sent whisper is recorded as the game sent it, after the game's word list. The server can filter it further, so the
  friend can receive a different text.
- A whisper that was not delivered is marked `Undelivered` with its reason, and is not sent again:

  | Reason | Meaning |
  |---|---|
  | `offline` | The friend is not signed in. |
  | `not friends` | The toons are not friends. |
  | `ignored` | The friend is on the toon's ignore list. |
  | `typed whispers off` | The server has typed whispers turned off. |
  | `blocked` | The server's chat filter refused the whisper: sent too fast, or the toon is muted. |

- The send box is available while the chat's toon is signed in to a pane.
- To start a new chat select New, then one of the toons signed in to the game, then one of its friends.
- Close hides a chat and keeps its history.
- With `Open new conversations on` in the settings, every whisper sent or received opens a chat in messages. Turn this off
  to control which chats show up in messages.
- Each chat keeps the last 500 messages in its history.

### Mirroring

Each pane has its own mirror setting. To mirror to all 4 panes regardless of which pane has focus it needs to be
turned on for each one.

A pane never receives its own keys back even if it has mirror on as well.

All keys pressed are sent to every mirror target.

### Keep awake

The game puts a toon to sleep after 2 minutes without movement and disconnects it 10 minutes later. With Keep awake on,
a pane with no input for 90 seconds receives a press of End: the task list opens for a moment and the game's idle timer
resets. The toon does not move.

### Settings

The settings panel has two sections.

- Hotkeys: keys assigned to game actions, such as WASD for movement. Assignments apply to every pane and are saved in
  `keys.json`. The game's default keys keep working.
- Options, saved in `settings.json`:
  - Hide exit button: hides the game's red exit button in every pane.
  - Hide chat history button: hides the game's History button next to Speed Chat in every pane.
  - Open new conversations: see [Messages](#messages).

### Volume

Scrolling over the speaker also adjusts the volume. The Windows volume mixer lists each pane's audio under its
WebView2 process, not under tta-multiclient, so its slider for the app does not work.

## Files

Stored in `%LOCALAPPDATA%\tta-multiclient`:

| File | Contents |
|---|---|
| `window.json` | Window position, open panes and volume. |
| `keys.json` | Hotkey assignments. |
| `settings.json` | Options. |
| `conversations.json` | Messenger chats: toon, friend, open, unread count. |
| `conversations\<toon id>-<friend id>.jsonl` | A chat's last 500 messages, in JSON Lines. |
| `profiles\slot1` to `profiles\slot4` | Browser profiles. Deleting one signs that slot out. |
| `logs\tta-multiclient.jsonl` | Log, in JSON Lines. |
