<a id="top"></a>

![SatisfactoryModManager Foundry — Satisfactory for Windows](assets/cover.svg)

<h1 align="center">SatisfactoryModManager Foundry</h1>

<p align="center">
  <strong>See which production lines depend on the next mod update.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · v1.3.0 “Shift Change”**  
> Installer and portable packages for Windows 10 and 11.
> The sample data below comes from the bundled example files.

## Why Foundry?

A logistics library is due for an update just before the next factory shift. Three mods depend on it. Which ones touch the rail hub, and which client still needs the previous version?

**SatisfactoryModManager Foundry** is an independent Windows fork of [satisfactorymodding/SatisfactoryModManager](https://github.com/satisfactorymodding/SatisfactoryModManager).
The original project installs Satisfactory mods and their dependencies, tracks updates and shares profiles.

The Foundry edition builds its workflow around **Impact map**, **Factory tags** and **Shift manifest**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Foundry |
| Release | [v1.3.0 · Shift Change](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [GNU GPL v3.0](https://github.com/satisfactorymodding/SatisfactoryModManager/blob/master/LICENSE) |

<a id="highlights"></a>

## What the fork adds

![Impact map · Factory tags · Shift manifest](assets/guide.svg)

### 01 · Impact map

**Follow reverse dependencies from a library to the mods that require it.**

Mark direct requirements separately from indirect ones.

> An unresolved dependency keeps the proposed change open for review.

### 02 · Factory tags

**Attach plant names such as Rail Hub or Refinery to individual mods.**

Filter the change list by the part of the factory you plan to inspect.

> Tags come from your notes and make no assumptions about objects in the world.

### 03 · Shift manifest

**Compare a server inventory with each client’s planned versions.**

Separate client-only exceptions from required shared packages.

> Save the accepted list with the game build and loader version for handover.

---

<a id="walkthrough"></a>

## Walkthrough

### North Works maintenance

The values and names in this example come from the bundled sample.

| Module | Server | Client | Review |
| --- | --- | --- | --- |
| Rail Library | 3.2 | 3.1 | Align the shared dependency. |
| Signal Gantry | 1.8 | 1.8 | Retest after the library update. |
| Map Tint | Absent | 2.0 | Confirm the client-only exception. |
| Ore Lift | 4.0 | 4.0 | Keep the refinery group unchanged. |

**What to check first**

Validate one machine from each affected facility in a disposable world.

**Where the example stops**

Manual facility tags can become outdated when a factory is rebuilt.

### Try the sample

Open [north-works.csv](assets/north-works.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
package,server,client,area
RailLibrary,3.2,3.1,RailHub
SignalGantry,1.8,1.8,RailHub
```

---

<a id="windows"></a>

## Windows packages

**Built for Windows x64.** Download the asset that matches your setup.

| Package | Asset |
| --- | --- |
| Installer | `SatisfactoryModManager-Foundry-1.3.0-win-x64-setup.exe` |
| Portable | `SatisfactoryModManager-Foundry-1.3.0-win-x64-portable.zip` |

SHA-256 checksums for both assets are listed in `SHA256SUMS.txt`.

### Before your first session

- **Required** · A Satisfactory installation with a compatible Satisfactory Mod Loader setup.
- **Preparation** · Back up the world and record the game build used by the server.
- **First check** · Check that the selected installation and factory profile refer to the same game branch.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **SatisfactoryModManager Foundry** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `SatisfactoryModManager-Foundry.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\SatisfactoryModManager-Foundry\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Plan a library update

1. Select Rail Library in the proposed profile.
2. Expand its dependents and filter by Rail Hub.
3. Write down one station and one signal to inspect in a test world.

### Prepare a server shift

1. Import the server manifest and select the target game build.
2. Review package differences with the person running the server.
3. Keep the profile staged until all required versions are available.

### Check the factory

1. Start a copy of the world on a test installation.
2. Visit the tagged facilities and check their modded machines.
3. Record the result before scheduling the production change.

### Keyboard shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Expand dependents |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Filter by facility |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Open the server comparison |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These shortcuts work in the Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### Empty dependency map

Local package metadata may be stale.

**Next step** · Refresh the catalog and verify the selected package version.

### Unexpected server conflict

The manifest may refer to a different game branch.

**Next step** · Compare game build and loader first.

### A tag has no matches

A package ID may have changed.

**Next step** · Reassign the tag after verifying the replacement package.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Does the map scan my factory save?</strong></summary>

No. It combines package dependency metadata with the facility names you enter.

</details>

<details>
<summary><strong>Can the planner patch a running server?</strong></summary>

The handover is a file for the server operator. Applying it is a separate maintenance task.

</details>

<details>
<summary><strong>Is a matching mod list enough?</strong></summary>

Check loader compatibility, game build and relevant configuration too. A test world catches problems a manifest cannot see.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [satisfactorymodding/SatisfactoryModManager](https://github.com/satisfactorymodding/SatisfactoryModManager).
The original authors maintain their own project and release schedule.

</details>

---

## Release checklist

The first Windows release is **Shift Change**.
The following checks cover the release.

- [x] Check that the selected installation and factory profile refer to the same game branch.
- [x] Validate one machine from each affected facility in a disposable world.
- [x] Compare the exported columns with [the example file](assets/north-works.csv).
- [x] Check the installer on a clean Windows x64 profile.
- [x] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.3.0

Print a maintenance sheet grouped by facility and assigned to individual operators.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Game branch, loader version, package IDs and one path through the dependency map.

**Add the environment**

- Windows version and architecture
- SatisfactoryModManager Foundry version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this fork is [satisfactorymodding/SatisfactoryModManager](https://github.com/satisfactorymodding/SatisfactoryModManager).
Credit belongs to satisfactorymodding and the upstream contributors for the original work.

**Upstream license** · [GNU GPL v3.0](https://github.com/satisfactorymodding/SatisfactoryModManager/blob/master/LICENSE)

Keep the original notices and license text with the fork. Provide the corresponding source for distributed builds under the applicable GPL terms.

SatisfactoryModManager Foundry is an independent fork.
Its name and sample data do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/satisfactorymodding/SatisfactoryModManager">Original project ↗</a>
</p>
