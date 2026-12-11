# Project Limit Five — Installation Guide

**Development Version:** 0.8.16  
**Platform:** Windows x64  
**Status:** Pre-Alpha

> Less Solitaire. More Duel.

---

## 1. System Requirements

Project Limit Five requires:

- A 64-bit Windows operating system.
- An existing, functional Project Ignis EDOPro installation.
- Write access to the EDOPro installation directory.
- The Project Limit Five Windows release package.

The standalone Windows release does not require:

- Python.
- PyInstaller.
- Scapy.
- Npcap.
- A modified EDOPro executable.
- A separate EDOPro fork.

Project Limit Five is an optional extension to an
existing EDOPro installation.

---

## 2. Download

The public Windows release will be available through
the Releases section of this GitHub repository.

The release package will follow this naming convention:

`LimitFive_v0.8.16_Windows_x64.zip`

Make sure to download the compiled Windows release
rather than the developer release builder.

The release builder is intended for developers who
want to compile the Control Center themselves.

---

## 3. First-Time Installation

### Step 1 — Extract the archive

Extract the downloaded ZIP archive to a directory
of your choice.

The archive does not need to be extracted directly
into the EDOPro installation directory.

### Step 2 — Close EDOPro

Make sure EDOPro is completely closed before
continuing with the installation.

### Step 3 — Launch the Control Center

Navigate to:

`script/Project_Limit_Five/`

Launch:

`LimitFive_ControlCenter.exe`

### Step 4 — Select your EDOPro installation

On the first launch, the Control Center will ask
you to select your EDOPro installation directory.

Select the main EDOPro folder.

The selected directory must contain the following:

- `config/configs.json`
- `script/`

The Control Center validates the selected directory
and installs the required integration files.

### Step 5 — Automatic configuration

The Control Center automatically:

- Copies the required Limit Five scripts.
- Registers the local Limit Five repository.
- Creates the required project directories.
- Saves the selected EDOPro installation path.

If the existing EDOPro user configuration needs to
be modified, a backup is created before the
configuration is replaced.

No manual Lua script installation is required.

### Step 6 — Start EDOPro

After the installation has completed successfully,
launch EDOPro normally.

Keep the Limit Five Control Center running.

---

## 4. Subsequent Launches

The Control Center remembers the selected
EDOPro installation directory.

For subsequent sessions:

1. Launch the Limit Five Control Center.
2. Launch EDOPro.
3. Select the appropriate play mode.
4. Activate Limit Five for the intended duel.

The installation directory does not need to be
selected again unless it has changed or is no
longer valid.

---

## 5. Control Center

The Control Center manages the activation of
Project Limit Five and the SP overlay.

### Available Controls

| Control | Function |
|---|---|
| Minimize | Minimise the Control Center. |
| Exit Overlay | Close the Control Center and overlay. |
| Open Project Folder | Open the installed project directory. |
| Change installation folder | Select another EDOPro installation. |
| Local | Select local play mode. |
| Host | Select network host mode. |
| Guest | Select network guest mode. |
| Arm next duel | Activate Limit Five for the next duel. |
| Continuous play | Keep Limit Five active for subsequent duels. |
| Disarm future duels | Disable Limit Five for future duels. |
| Opponent went first / Swap SP displays | Adjust the SP display perspective. |

---

## 6. Activation Modes

### 6.1 Arm Next Duel

Select **Arm next duel** to activate Project Limit Five
for the next supported duel.

This mode is intended for individual test duels.

### 6.2 Continuous Play

Select **Continuous play** to keep Project Limit Five
active for subsequent duels, including rematches.

This mode is intended for extended playtesting sessions.

### 6.3 Disarm Future Duels

Select **Disarm future duels** to prevent Project
Limit Five from activating in subsequent duels.

Changing the activation state does not modify
the rules of an already active duel.

Always disarm Limit Five before joining public servers.

---

## 7. Local Play

Local play is the recommended starting point
for new Alpha testers.

1. Launch the Control Center.
2. Launch EDOPro.
3. Select **Local** in the Control Center.
4. Select **Arm next duel** or **Continuous play**.
5. Start a supported local duel.
6. Verify that the SP overlay is active.

Both players should begin the duel with 5 SP.

The SP values should update after successful
Special Summons and reset at the beginning
of each turn.

Local testing is particularly useful for:

- Learning the ruleset.
- Testing existing decks.
- Investigating individual card interactions.
- Verifying summoning costs.
- Practising resource management.
- Testing specific gameplay scenarios.

---

## 8. SP Overlay

The overlay displays the available Summoning Points
for both players.

Each player has an independent SP budget.

The intended display orientation is:

| Position | Player |
|---|---|
| Left | Your Summoning Points |
| Right | Your opponent's Summoning Points |

### Manual Perspective Adjustment

The current implementation requires manual
player perspective adjustment.

Locate the following option in the Control Center:

**SP display perspective**

`Opponent went first / Swap SP displays`

Configure this option according to the player
who started the duel.

| Starting Player | Checkbox |
|---|---|
| You went first | Unchecked |
| Your opponent went first | Checked |

Set this option at the beginning of each duel,
once the starting player is known.

Do not change the setting when the turn changes.

This option only changes the visual assignment
of the SP displays.

It does not change the ruleset, the actual SP
budgets or the outcome of the duel.

Automatic perspective detection is not included
in the current version.

---

## 9. Private Multiplayer

Project Limit Five includes Host and Guest modes
for private network playtesting.

These modes are intended for private LAN or
trusted VPN environments.

The Control Center provides configuration fields for:

- Host IPv4 address.
- Guest connection to the host IPv4 address.
- Shared session token.
- Network port 8765.

Both participants should use the same compatible
Project Limit Five version.

The shared session token must match.

Private multiplayer functionality remains subject
to further independent testing during the Alpha.

Do not expose the Limit Five network service
directly to the public internet.

Project Limit Five is not intended for use in
public EDOPro matchmaking.

---

## 10. Changing the EDOPro Installation Directory

The selected EDOPro installation can be changed
at any time between play sessions.

1. Close EDOPro.
2. Locate the **EDOPro installation** section
   in the Control Center.
3. Select **Change installation folder**.
4. Select the new EDOPro installation directory.
5. Allow the automatic configuration to complete.
6. Restart EDOPro.

The previous installation is deactivated but its
Limit Five integration files are not automatically
removed.

---

## 11. Configuration Storage

The selected EDOPro installation path is stored
in the current Windows user's local application
data directory.

Configuration file:

`%LOCALAPPDATA%/ProjectLimitFive/settings.json`

The configuration is independent of the location
of the Control Center executable.

If the saved installation directory becomes
invalid, the Control Center will request a
valid installation directory again.

---

## 12. Administrator Permissions

Administrator permissions are not generally
required when the selected EDOPro directory
is writable by the current Windows user.

However, installations located in protected
Windows directories may require additional
permissions.

Examples include:

- `C:\Program Files\`
- `C:\Program Files (x86)\`

A user-writable EDOPro installation directory
is recommended.

Both the Control Center and EDOPro must have
sufficient permissions to access the required
project files.

Do not disable Windows security features
to bypass installation problems.

---

## 13. EDOPro Integration

Project Limit Five installs the following
integration files into the selected EDOPro directory:

- `script/LimitFive_Config.lua`
- `script/LimitFive_Core.lua`
- `script/LimitFive_UI.lua`
- `repositories/Project_Limit_Five/script/init.lua`
- `repositories/Project_Limit_Five/activation.txt`

The integration also registers a local repository
through the EDOPro user configuration.

The EDOPro executable itself is not replaced
or modified.

If an existing user configuration is changed,
the installer creates a backup using the
following naming pattern:

`user_configs.limitfive-backup-*.json`

---

## 14. Returning to Standard Gameplay

To return to standard gameplay:

1. Finish the current Limit Five duel.
2. Select **Disarm future duels**.
3. Close the Control Center if desired.
4. Start a new standard duel.

The presence of the installed integration files
does not require Limit Five to remain active.

Always verify that Limit Five is disarmed before
joining public servers.

---

## 15. Troubleshooting

### The installation directory is not accepted

Make sure you selected the main EDOPro installation
directory rather than one of its subdirectories.

The directory must contain `config/configs.json`
and the `script` folder.

### The installation cannot write files

Check whether your Windows user has sufficient
write permissions for the selected directory.

Close EDOPro before attempting installation again.

### The SP overlay does not appear

Check that:

- The Control Center is running.
- The correct EDOPro installation is selected.
- The intended play mode is selected.
- Limit Five was activated before the duel.
- The duel is running in a supported environment.

### The SP displays are reversed

Adjust:

**Opponent went first / Swap SP displays**

Do not change the option when the turn changes.

### Summoning Points behave unexpectedly

Record the following information:

- Project Limit Five version.
- EDOPro version.
- Cards involved.
- Available SP before the action.
- Expected behaviour.
- Observed behaviour.
- Relevant screenshots or replay information.

Report the issue through the GitHub Issues section.

---

## 16. Developer Build

This section is intended for developers.

Building the Windows release requires:

- 64-bit Windows.
- A compatible 64-bit Python installation.
- PyInstaller.

The developer release builder contains:

`Build_Windows_Release.cmd`

Running this file compiles the standalone
Control Center executable and packages the
required integration files.

The generated Windows release archive is
intended for distribution to Alpha testers.

Players using the compiled release do not
need to perform this build process.

---

## 17. Alpha Testing Notice

Project Limit Five is experimental software
and an experimental alternative ruleset.

The current implementation has undergone
initial development testing.

Further independent testing is required,
particularly across different Windows systems,
EDOPro installations and network environments.

Unexpected behaviour should be reported
rather than assumed to be an intended rule.

---

## PROJECT LIMIT FIVE

**Limit Execution Complexity.**

**Encourage Decision Complexity.**

**Promote Strategic Uncertainty.**

### Less Solitaire. More Duel.

---

[Return to Project Overview](../README.md)

[Read the Rulebook](RULEBOOK.md)

[Read the Design Philosophy](DESIGN_PHILOSOPHY.md)
