# Live Collaboration

[Sequencer Tab](Sequencer-Tab) › **Live Collaboration**

Live collaboration lets several people edit one sequence at the same time, each on their own computer or iPad. One person **hosts** the open sequence and the others **join** it. Every change anyone makes shows up for everyone else straight away: effects, layers, rows and timing, and also the layout and controllers.

Sessions run on the local network between Windows, macOS, Linux and iPad, in any mix. On a Mac or iPad a session can also run over **SharePlay** (a FaceTime call or a Messages conversation), so people who aren't on the same network can work together.

> [!IMPORTANT]
> Live collaboration is a **beta** feature and is **off by default**. Turn it on first (see [Turning It On](#turning-it-on)). Everyone in a session must use the same version of xLights; a device with another version is refused with *This session uses a different version of xLights. Update every device to the same version.*

Live collaboration is not the same as a [shared show folder](Shared-Show-Folders). A shared show folder is one set of files that several people open and save at different times, with xLights merging their saved changes. A live session is one sequence open on several devices at once, with each edit sent to the others as it is made; nobody's show folder is written to except by the host when they save.

## Turning It On

On Windows, macOS and Linux, tick **Live collaboration (beta)** in [Preferences › Other](Preferences-Other#live-collaboration-beta) (tooltip: *Host or join sessions where several people edit one sequence at once (File > Collaborate).*). This adds the **Collaborate** submenu to the **File** menu, just below **Close Sequence**.

| Setting | Meaning |
|---|---|
| **Live collaboration (beta)** | Shows **File › Collaborate** and lets this computer host and join sessions. Off by default. On a Mac it also starts watching for SharePlay sessions offered in a FaceTime call |

The first time you host or join, xLights asks for *Your name, as the others in the session will see it:*. It starts with your computer user name and remembers what you type.

On iPad, turn on **Live collaboration (beta)** in the **Collaboration** section of the **Folders** settings (the folder button in the toolbar, or **Configure Folders…**). There you can also set **Your name in sessions**. See [On iPad](#on-ipad).

## The Collaborate Menu

| Item | What it does |
|---|---|
| **Host Session...** | Shares the open sequence with others on this network. See [Hosting a Session](#hosting-a-session) |
| **Host via SharePlay - Start in FaceTime Call** / **Host via SharePlay - Invite with Messages...** | *macOS only.* Shares the open sequence with the people in your FaceTime call, or invites people through Messages. Shows as **Host via SharePlay (not available)** when SharePlay can't be used. See [SharePlay](#shareplay-macos-and-ipad) |
| **Join Session...** | Lists the sessions you can join. See [Joining a Session](#joining-a-session) |
| **Session Window...** | Opens the **Live Collaboration** window (see [The Session Window](#the-session-window)) |
| **End Session** / **Leave Session** | The host ends the session for everyone; anyone else leaves it |

While a session is running, a button in the status bar at the bottom of the window shows its state, for example *Hosting with 2 others (3)* or *In Sam's session*, prefixed with *View only -* if you are a viewer. Hover over it to see who is in the session; click it to open the session window. Short notices about the session, such as an edit that couldn't be made, appear in the status bar next to it, with a **Dismiss** button.

<!-- SCREENSHOT: File > Collaborate submenu on Windows, and the status bar session button reading "Hosting with 1 other (2)" -->

## Hosting a Session

1. Open the sequence you want to share. A session always shares the open sequence (*Open a sequence first: a session shares the open sequence.*).
2. Choose **File › Collaborate › Host Session...**. If the sequence has unsaved changes you are asked to save it first, so everyone starts from the saved file.
3. Enter your name.
4. The **Live Collaboration** window opens with a 6-digit **Pairing code - give it to the people joining:**. Give the code to the people who will join.

On Windows and Linux the window also shows *If the session isn't listed for someone, they can join by address:* followed by this computer's addresses, such as `192.168.1.20:50000`. Give one of these to anyone whose computer can't find the session in the list (see [Joining by Address](#joining-by-address)).

The host is the only one who saves. You can save the sequence whenever you like during the session (it holds everyone's edits), and again when you end it: **End Session** asks *Save the sequence before ending the session?* if there are unsaved changes. The host is also the only one who can:

- save the layout and controllers,
- upload to controllers and output to lights,
- use **Restore Backup** and **Cleanup File Locations**, which change the show folder's files.

On anyone else's computer these are disabled, with the reason *Only the session host can ...*. Output to lights is turned off on a computer that joins a session.

Closing the sequence ends the session for everyone (*Closing the sequence ends the collaboration session for everyone. Close it?*). Scripts and automation can't close a sequence that is in a session; end the session in xLights first.

## Joining a Session

1. Choose **File › Collaborate › Join Session...**. The **Join Collaboration Session** window lists *Sessions on this network:* (on a Mac, *Sessions on this network or in your SharePlay call:*), each shown as the sequence name and the host's name.
2. Select the session and type the 6-digit code into **Pairing code:**. A SharePlay session doesn't need a code.
3. Tick **Fetch show files that differ from the host's** if your show files might not match the host's (see [Show Files](#show-files)).
4. Click **Join** and enter your name.

If a sequence is open it is closed first, asking about unsaved changes. The session then sends you its copy of the sequence, and the status button shows *Checking show files...*, then *Receiving the sequence...*, then *In Sam's session*.

<!-- SCREENSHOT: Join Collaboration Session window with one session listed, the Pairing code box, Or join by address box and the Fetch show files tick box -->

### Joining by Address

Computers find each other's sessions with DNS-SD (Bonjour, service `_xlights-collab._tcp`). Where that doesn't work, a Windows or Linux computer can join by address instead: type the address the host's session window shows into **Or join by address:** (for example `192.168.1.20:50000`) together with the pairing code. This box is only on Windows and Linux, and only a host on Windows or Linux can be joined this way.

Joining by address is needed when:

- the computer is running a version of Windows older than Windows 10, which can't browse for sessions,
- on Linux, the Avahi service isn't running (*Finding sessions needs the Avahi service (avahi-daemon), which isn't running. You can still join by address.*),
- the network drops the multicast traffic that browsing uses.

> [!NOTE]
> The host listens on a TCP port chosen when the session starts, so the port in the address changes from session to session. The connection is encrypted, and the pairing code is the key, so only people who have the code can join.

On iPad, xLights asks for permission to use the local network. If it was refused, turn it on in **Settings › Privacy & Security › Local Network**.

### Show Files

When you join, the host's show files that the sequence needs are compared with yours. Your own show folder is never changed by a session.

| What differs | What happens |
|---|---|
| Nothing | The session opens against your own show folder |
| The layout or controllers | The session runs on a temporary copy of the host's show, with the session's layout |
| The audio | With **Fetch show files that differ from the host's** ticked, the host's audio is copied into the temporary copy. Without it, the join is refused: *This device's audio differs from the host's: ...* |
| Other media (images, videos, shaders...) | Fetched into the temporary copy when the tick box is on. Otherwise it is only reported: effects using a missing file render blank, and effects using a different file render differently |

The session window shows what was found, under *Using a copy of the host's show files for this session.*, *Fetched from the host:*, *Missing here (those effects render blank):* and *Different here (those effects render differently):*.

Media that someone adds during the session (for example a picture for a Pictures effect) is sent to everyone else too.

### Your Copy of the Sequence

Anyone who joins works on a temporary copy of the sequence, which is deleted when the session ends; only the host's copy is the real file. On a joined computer, **Save** works as **Save As**, so you can never save over the host's file.

To keep your copy after the session, save it under a new name. If the session was running on a copy of the host's show, the status bar offers **Save a Copy...** when the session ends or you leave (it is also in the session window). It asks for an empty folder (*Choose an empty folder for a copy of the host's show and this sequence*), copies the host's show into it and saves the sequence there, so the copy works on its own. Afterwards xLights goes back to your own show folder.

## Working Together

Each person in the session has a colour. On the sequencer you can see where the others are and what they are doing:

- a band on the timeline over the part of the sequence each person has on screen,
- a coloured stripe on the row headings of the rows each person has effects selected in,
- a coloured outline around the effects each person has selected,
- the person's initials on the effect they have open in the effect settings, and *Sam is editing this effect* at the top of the effect settings panel when you open the same one,
- a short flash on effects that someone else has just changed.

On the Layout tab, the models and objects that others have selected are outlined in their colour.

Edits are checked by the host in the order they arrive. If two people change the same thing at once, the later edit is not made and a notice says why, for example:

| Notice | Meaning |
|---|---|
| *Someone placed an effect there first* | Another effect now takes that place. Click **Put on New Layer** to add yours on a new layer instead |
| *That effect, layer or row was deleted by Sam* | The thing you changed is gone |
| *Sam changed that effect's type first, so the change wasn't made* | |
| *That row is assigned to Sam* | See [Rows Assigned to One Person](#rows-assigned-to-one-person) |
| *You're a viewer in this session, so you can't make changes* | See [Viewers and Editors](#viewers-and-editors) |

**Undo** and **Redo** work on your own edits only. If someone else has changed the effect since, the undo is refused with, for example, *Can't undo - that effect was changed by Sam*. The undo history is cleared when a session starts and when it ends.

**Sequence Settings** can't be changed during a session (*Sequence settings are locked during a collaboration session*).

## The Session Window

The **Live Collaboration** window (**File › Collaborate › Session Window...**, or click the status bar button) shows the session's state and:

| Part | What it shows or does |
|---|---|
| **Pairing code - give it to the people joining:** | *Host only.* The 6-digit code. For a SharePlay session it reads *Shared over SharePlay - everyone in the call can join:* and shows **SharePlay** |
| Join addresses | *Host on Windows or Linux.* The addresses to [join by address](#joining-by-address) |
| Participants list | **Name** (with *(you)* and *- host*), **Device** (mac, windows, linux or ipad), **Role** (**Editor** or **Viewer**) and **Rows** (the rows assigned to that person), with each person's colour |
| **Make Viewer** / **Make Editor** | *Host only.* Changes the role of the selected person |
| **New people join as viewers** | *Host only.* Everyone who joins from now on starts as a viewer |
| Report | *Joined computers.* What was found when comparing show files (see [Show Files](#show-files)) |
| **End Session** / **Leave Session** | Ends or leaves the session |
| **Save a Copy...** | After the session, on a joined computer that used a copy of the host's show |
| **Close** | Hides the window; the session carries on |

<!-- SCREENSHOT: Live Collaboration session window on the host, with the pairing code, two participants (one a viewer), the Make Viewer button and New people join as viewers -->

## Viewers and Editors

Everyone joins as an **Editor** unless the host ticked **New people join as viewers**. A **Viewer** sees the sequence and everyone's changes but can't change anything: their edits, undo and redo are refused, and the layout is read-only for them (*You're a viewer in this session, so the layout is read-only*). The status button on their computer starts with *View only*.

The host changes someone's role by selecting them in the session window and clicking **Make Viewer** or **Make Editor**. The person is told (*The host made you a viewer: you can watch but not change the sequence* or *The host made you an editor: you can change the sequence again*). The host is always an editor.

## Rows Assigned to One Person

A row can be assigned to one person, so that only they can change it. This is a way to split up the work, for example one person on the mega tree and another on the arches.

Right-click a row heading in the sequencer (see [Row Heading Menu](Sequencer-Tab-Models#row-heading-menu)) while a session is running. The items are at the bottom of the menu, above **Edit Display Elements**:

| Item | Who sees it | What it does |
|---|---|---|
| **Assign to** › *name* | The host | Assigns the row to one of the editors (the host's own name shows with *(you)*) |
| **Assign to Me** | Other editors | Assigns the row to yourself |
| **Assigned to Sam** / **Assigned to you** | Everyone, when the row is assigned | Shows who has the row (not clickable) |
| **Release** | The host, and the person who has the row | Removes the assignment |

These items don't appear for viewers, or for node rows.

<!-- SCREENSHOT: row heading right-click menu on the host during a session, with the Assign to submenu listing two names -->

An assignment covers more than the row itself:

- assigning a model also covers its submodel and strand rows,
- assigning a model group covers the group's row and every model in the group (including models in nested groups, and their submodels and strands),
- a timing track is covered only by its own assignment.

Assigned rows are marked in the row headings in the owner's colour, and the session window lists each person's rows. An assignment ends when the person leaves the session or is made a viewer, or when the row is deleted.

## Editing the Layout and Controllers

During a session, editors can change the layout and controllers on the Layout and Controllers tabs as well as the sequence. Changes reach everyone as they are made. Only the host can save them (with **Save** on the Layout tab), just like the sequence; on everyone else's computer the save button is disabled.

Editors that work on a single model are locked while someone has them open, so two people can't change the same model's definitions at once. While one person has one of these open, anyone else who tries to open it for the same model is told, for example, *Sam is editing Arch 1's submodels.*, and the model shows as read-only for them:

- **Submodels**, **Faces** and **States** (see [SubModels](Layout-Tab-SubModels)),
- the **Custom Model** editor (see [Custom Model](Custom-Model)),
- **Node names**, **Aliases** and the **Dimming curve**,
- DMX setup for **Servo 3D** and **Skull** models, and **Position zones** for **Moving Head Adv** models,
- **Aliases** on a model group.

The changes made in one of these editors are sent to the others when it is closed.

If the layout can't be shared at the start of a session, it stays locked for everyone until the session ends.

## When the Host Drops Out

If the host's computer goes away without ending the session (it crashes, sleeps or loses the network), another participant takes over as host and the session carries on, on the local network and over SharePlay. The host keeps a running order of who would take over: people whose copy is up to date first, then whoever joined earliest. While this happens the status reads *Sam left - taking over as host...* or *Sam left - reconnecting...*, and you can keep working; no edit anyone received is lost.

A notice then says *Sam left; you are now hosting.* or *Sam left; Alex is now hosting.* The new host is the one who saves from then on. Because their sequence is the session's temporary copy, **Save** on their computer works as **Save As**. If the old host comes back, they join again like anyone else.

If nobody can take over, the session ends with *The host left and no one could take over the session.* and everyone keeps their copy of the sequence, which they can save under a new name.

When the host **ends** the session on purpose, nobody takes over: the session ends for everyone with *The host ended the session.*

## SharePlay (macOS and iPad)

On a Mac or iPad, a session can run over SharePlay instead of the local network, so the people don't need to be on the same network. SharePlay is Apple-only: Windows and Linux computers can't host or join SharePlay sessions.

- **Host via SharePlay - Start in FaceTime Call** starts the session for everyone in the FaceTime call you are in.
- **Host via SharePlay - Invite with Messages...** invites people through Messages or FaceTime.

No pairing code is needed: a SharePlay session is limited to the people in the call. When someone in your call starts a session, a notice says, for example, *Sam started a SharePlay session for 'MySong.xsq'* with a **Join...** button; the session is also listed in **Join Session...** marked *(SharePlay)*.

## Limitations

- Live collaboration is a beta, off by default.
- Everyone must use the same xLights version.
- One sequence per session. Only the host saves; the sequence, layout and controllers are written to the host's show folder only.
- Sequence Settings are locked during a session.
- Only the host can output to lights or upload to controllers.
- A session holds up to 64 people (*This session is full.*).
- Joining by address works only on Windows and Linux, and only to a host on Windows or Linux.
- SharePlay sessions are only on macOS and iPad.

## On iPad

xLights for iPad works the same way, with these differences:

- Turn it on with **Live collaboration (beta)** in the **Collaboration** section of the **Folders** settings. The description reads *Edit a sequence together with other Macs and iPads on the same network. Adds Collaborate to the sequencer toolbar and Join Session to the sequence list.*
- To host, open the sequence and tap the **Collaborate** button (two people) in the sequencer toolbar, then **Start Session**, or under **Host via SharePlay** tap **Start in FaceTime call** or **Invite with Messages…**. Save the sequence first; **Start Session** is disabled while it has unsaved changes.
- To join, tap the **Join Session** button in the sequence list, pick the session under **On This Network**, and enter the pairing code. iPad can't join by address.
- **Fetch show files that differ** copies the host's audio and media into a separate session folder. A different layout is replaced by the session's in a separate copy either way.
- The host's participants list has **Make Viewer** / **Make Editor** for each person and a **New people join as viewers** toggle.
- Rows are assigned from the row heading's long-press menu, with the same **Assign to**, **Assign to Me** and **Release** items.
- The layout and controllers can be edited during a session, as on the desktop.
- Ending a session with unsaved changes offers **Save and End** or **End Without Saving**. After leaving a session, **Save a Copy…** keeps your copy under another name.

## See Also

- [Shared Show Folders](Shared-Show-Folders)
- [Automation](Automation#while-a-client-works): scripts and AI assistants show up like collaborators
- [Menus › File](Menus-File#collaborate)
- [Preferences › Other](Preferences-Other)
- [Edit menu: what Undo covers](Menus-Edit#what-undo-covers)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (README.txt, src-ui-wx/app-shell/Collaboration.cpp, src-ui-wx/app-shell/Collaboration.h, src-ui-wx/preferences/OtherSettingsPanel.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp, src-core/collab/CollabController.cpp, CollabController.h, CollabSession.cpp, CollabSession.h, CollabRoles.h, CollabNetPortable.cpp, CollabNetWire.h, src-iPad/App/CollaborationViews.swift, Collaboration.swift, FolderConfigView.swift, SequencerView.swift, XLightsApp.swift); originally from manual new page -->
