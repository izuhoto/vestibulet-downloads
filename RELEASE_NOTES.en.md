# Vestibulet v1.0.31 2026-12-21

This release treats backup files whose names end with `~` as hidden files in the filer.

#### Changes

- In the filer, backup files whose names end with `~` are now shown only when showing hidden files is turned on, and hidden when it is turned off.

# Vestibulet v1.0.30 2026-12-18

This release makes it easier to read bookmarks and related items together from the terminal or other tools.

#### Changes

- From the terminal or external tools, you can now get your list of bookmarks and the related items linked to a chosen item in one step.

# Vestibulet v1.0.29 2026-12-15

This release makes it easier to add selected items from Related Items to Bookmarks.

#### Changes

- You can add selected items in Related Items to Bookmarks. Use the right-click menu, or Cmd+D. Items that are already in Bookmarks are left as they are, and a short message tells you so.

# Vestibulet v1.0.28 2026-12-15

This release makes it easier to choose the filer list order from the keyboard, and to follow a long folder location.

#### Changes

- You can choose the list order with g, then Shift+S, or with “Sort Columns” in Cmd+Shift+P. You can pick the column, ascending or descending, and for date columns whether folders stay first, in one step. Type to narrow the list; Japanese and English both match. You can choose a column even when it is hidden. The order applies to the list you are currently using.
- The current order appears at the right end of the path. Click it to open the same order choices. It still appears when that column is hidden.
- When the path is long, the start and the current folder stay visible, and the middle is replaced with …. A long current folder name also keeps both ends and shortens the middle. While the path is shortened, hover it to see the full path. Click … to see the folders from top to bottom, and choose one to go there.
- The “Active” label on the list you are using is easier to notice, with a different color.

# Vestibulet v1.0.27 2026-12-01

This release makes disconnected-disk favorites easier to keep track of in the filer, and lets you adjust list text size.

#### Changes

- When a network disk or similar location is disconnected, favorites and bookmarks stay in the sidebar in a dimmed state instead of disappearing. You cannot open them with a click. When reconnecting is possible, use Mount from the right-click menu.
- In Settings, you can choose the list text size for the filer and for File Search separately, in five steps. The setting applies to list rows only.

# Vestibulet v1.0.26 2026-11-26

This release makes favorites, connected disks, and folder shortcuts easier to use in the filer.

#### Changes

- You can now add items to favorites from a keyboard shortcut (g, then a) and from Actions. A confirmation appears before adding.
- Removing a favorite from the sidebar with a right-click now asks for confirmation.
- Connected disks in the sidebar more clearly show when a disk is attached but not yet usable. From the right-click menu, you can unmount or eject a USB drive, or disconnect a network disk, after a confirmation.
- You can open a folder symbolic link at its real destination (g, then p, Actions, or the right-click menu).
- Hovering a sidebar item makes the current row easier to see.

# Vestibulet v1.0.25 2026-11-17

This release makes date sorting and lists clearer in the filer and File Search when a date is missing.

#### Changes

- When Date Last Opened is empty, the modified date (or the created date if that is also missing) appears in light parentheses and is used for sorting.
- When Date Modified is empty, the created date appears the same way and is used for sorting.
- Items with no usable date appear at the end when sorting newest first, and at the start when sorting oldest first.

# Vestibulet v1.0.24 2026-11-14

This release makes it easier to add items to the shelf or open the filer from the terminal or a URL, including when to show the window and which file ends up selected. The in-app URL guide is updated to match.

#### Changes

- When you add items to the shelf from the terminal, you can pass `--show` to open the shelf window afterward.
- You can also add to the shelf with a URL, and choose whether to show the window at the same time. There is a URL that only opens the shelf window.
- When you open the filer from the terminal or a URL with a file path, the filer opens that file’s folder and selects the file. A folder path still opens that folder, as before.

# Vestibulet v1.0.23 2026-11-13

This release makes Go to Location history actions easier to use, and improves checking shortcuts and seeing what each button does.

#### Changes

- In Go to Location (g, then s), you can right-click an item—or use Cmd+Shift+P—to act on that entry: add to favorites or bookmarks, send to the shelf, open in the other pane, remove from history, and more. Removing from history asks for confirmation and uses Cmd+Delete (or Cmd+Forward Delete).
- The shortcut list in the filer and File Search (?) can be narrowed by typing. Cmd+F or / also focuses the filter field.

# Vestibulet v1.0.22 2026-11-12

This release makes it easier to return to recent folders and files in the filer, save links from a browser, and jump to a typed location.

#### Changes

- You can drop a link from a browser into the filer to save it as an internet location, similar to Finder.
- Go to Location (g, then s) now includes recent folders and files as well as your usual places. You can switch between showing everything, folder history only, file history only, or places only, resize the window, and see each path in the list.
- With Shift+Cmd+G, if you enter a file location, the filer opens that file’s folder and selects the file.

# Vestibulet v1.0.21 2026-11-06

This release makes it easier to review files in the current filer folder, and to send selected folders into a new File Search.

#### Changes

- Files in the current folder can now appear as thumbnails under the list, keeping their original shape. Turn them on for the current tab from the Thumbnails checkbox in the toolbar, or with Control+W, then T, and adjust their size there.
- When you go up to the parent folder, the folder you just left is selected.
- You can show or hide hidden files by pressing g, then .
- You can drag several selected items together to copy or move them. Inside the filer, a drop copies and an Option-drop moves. A drop in Finder copies every selected item.
- Where items cannot be moved to the Trash, you can delete them immediately after a confirmation. This cannot be undone.
- Selected folders in the filer can be sent to File Search as a new search. Files in the selection are left out, and a search you already have open stays as it is. Use g, then /, the “New Search in File Search” context menu, or Actions.

# Vestibulet v1.0.20 2026-11-03

This release makes app-routing shortcuts and window closing feel consistent across Vestibulet windows, and also tightens memory use.

#### Changes

- The shortcuts you used in Finder to open with a rule or choose an app now also work in Vestibulet windows such as the filer, File Search, Bookmarks, and Related Items. If you change the keys in Settings, the same keys apply in both places.
- You can close the current window with Cmd+Shift+W in any Vestibulet window. Cmd+W still does what it did before on each screen (close a tab or close the window).
- Memory use for the filer and File Search was revised so it is less likely to keep growing after longer sessions.

# Vestibulet v1.0.19 2026-11-01

This release makes it easier to open items in the filer from Search and Bookmarks, and clarifies tabs and multi-item selection.

#### Changes

- From File Search, Bookmarks, Related Items, and similar places, you can open the selected items in the Vestibulet filer. Files open with that item selected; folders open into that folder.
- When you open many items in the filer at once, a confirmation appears, and it now shows on the first try.
- Paths under your home folder are easier to read when you open those locations.
- When there are many tabs, the tab strip scrolls so the tab you are using stays in view.
- File Search results now let you check multiple items and act on them together, in the same way as the filer.
- The filer and File Search now show how many items are currently targeted (selected or checked).

# Vestibulet v1.0.18 2026-11-01

This release makes it easier to open files and folders with the app you want, improves everyday filer workflows, and lets you carry settings to another Mac.

#### Changes

- You can open items with a preset rule, or choose an app on the spot.
- The same open flow is available from Finder, and from the context menus in File Search, Bookmarks, and Related Items.
- You can export your library, filer favorites, shortcuts, and related settings, then import them on another Mac.
- Related Items and File Search now feel closer to the filer for moving through and selecting items.

# Vestibulet v1.0.17 2026-10-30

This release improves filer favorites and date sorting, makes folder shortcuts easier to open, and brings more filer-like controls to File Search.

#### Changes

- Filer favorites can now have alternate names that make them easier to find when jumping to a location.
- When sorting by date modified or date created, you can keep folders grouped first or mix folders and files in one list.
- In File Search, saved search conditions are quicker to pick, and you can edit each condition’s name and search alias more easily.
- File Search results now support more filer-like moves, finding names in the list, and viewing a shortcut help sheet.

# Vestibulet v1.0.16 2026-10-30

This release adds a dual-pane filer so you can move between folders, tidy files, and compare folders more easily. File Search also gets a small usability improvement.

#### Changes

- You can open a dual-pane filer from the menu or a keyboard shortcut.
- Jump quickly from the sidebar to common places, favorites, and connected disks.
- Compare two folders in a dedicated window, or review differences between two files.
- Find names in the current list, narrow what is shown, and apply common filters from presets.

# Vestibulet v1.0.15 2026-09-25

This release makes opening items from File Search results feel more natural.

#### Changes

- File Search results can now be opened by double-clicking an item.

# Vestibulet v1.0.14 2026-09-24

This release makes saved File Search conditions and search results easier to organize, and lets you choose how copied paths from search results are formatted.

#### Changes

- Saved File Search conditions can now be renamed in place.
- Saved File Search conditions can now be reordered by dragging them or using the menu.
- Search result columns can now be reordered by dragging them or using the menu.
- Search result column widths can now be adjusted by dragging, and double-clicking a divider fits the column to its contents.
- When a search result name or location is long, hovering over it now makes the full text easier to check.
- Copy Path in File Search results now lets you choose the path format that fits your use.
- Paths that include Japanese file or folder names now copy in a form that works more smoothly when pasted into Terminal and other tools.
- Renaming a saved condition no longer switches away from the search conditions you are currently editing.

# Vestibulet v1.0.13 2026-09-23

This release adds File Search, so you can find files and folders by conditions and send results straight to the shelf or open them in place.

#### Changes

- Added File Search from the menu bar, the shelf toolbar, and a keyboard shortcut.
- Search inside chosen folders, exclude folders, and filter by name, text, kind, date created, date modified, and date last used.
- Window and Quick Look commands now bring Vestibulet back to the front more consistently.

# Vestibulet v1.0.12 2026-08-31

This release fixes file additions from Terminal so files are found correctly after they appear on the shelf.

#### Changes

- Fixed a case where files added from Terminal could show as missing on the shelf even though they existed.
- File locations typed from the folder you are working in, including `~` home-folder shortcuts and `./` prefixes, now point to the expected file.

# Vestibulet v1.0.11 2026-08-26

This release makes temporary shelves and Mini Shelf more reliable across workspaces, so they open where you are instead of getting stuck on another desktop.

#### Changes

- Fixed a case where edge and cursor-near temporary shelves could appear only on one workspace.
- Fixed a case where opening Mini Shelf could unexpectedly switch you back to a previous workspace.

# Vestibulet v1.0.10 2026-08-08

This release makes temporary shelves and Mini Shelf more reliable during drag workflows, especially when moving across Spaces or canceling drags with ESC.

#### Changes

- Fixed cases where edge and cursor-near temporary shelves could stop appearing after switching workspaces (Spaces) or after the app had been hidden.
- When the cursor-near temporary shelf is visible and you move to the screen edge, Vestibulet now switches to the edge shelf and restores the cursor-near shelf after you leave the edge.
- After dismissing a temporary shelf with ESC, pressing ESC again now reaches the source app so the current drag can be canceled.
- If Vestibulet is brought to the front unexpectedly during a drag, it now restores focus to the original app so ESC-based drag cancellation still works.
- When dragging items out of the main shelf leaves it empty, the shelf window now closes automatically. It stays open when items remain or the drag is canceled.
- Window presentation commands now unhide Vestibulet when needed, so the shelf, Related Items, Folder Bookmarks, Settings, About and guide windows, and Quick Look previews can appear after the app was hidden.

# Vestibulet v1.0.9 2026-07-29

This release makes the shelf easier to keep in reach while you work by letting it stay above normal windows.

#### Changes

- The shelf window now appears above normal windows by default.
- Added a toolbar pin button to turn the shelf's always-on-top behavior on or off. The setting is saved for future launches.

# Vestibulet v1.0.8 2026-07-29

This release makes the shelf easier to use across multiple desktops (Spaces) and improves how groups appear in Mini Shelf (egress).

#### Changes

- While the shelf window is open, it now appears on all workspaces, so you can drop items in or out without switching Spaces.
- In Mini Shelf (egress), group rows now show child item names within the available space, in addition to the group name (with “+N more” when there are too many to list).

# Vestibulet v1.0.7 2026-07-29

This release improves the window behavior after opening items from Folder Bookmarks and Related Items.

#### Changes

- Folder Bookmarks and Related Items now close their window after the normal Open action succeeds for all selected items.
- Hold `Shift` while opening to keep the window open.
- In Folder Bookmarks, `⌘O` / `Return` opens and closes, while `⇧⌘O` / `⇧Return` opens and keeps the window.
- In Related Items, `⌘O` opens and closes, while `⇧⌘O` opens and keeps the window.
- The same behavior now applies to Open buttons, double-click actions, and context menu actions.
- Added menu items, shortcut hints, and tooltips for the “keep window open” flow.

# Vestibulet v1.0.6 2026-07-07

### New
- **Double-click** or right-click **Execute** to open items in the Related Items and Bookmark windows
- Right-click **Copy Path** / **Copy Link** now support multiple checked items

### Target selection
- Checked items → all checked
- No checks → clicked row only

# Vestibulet v1.0.5 2026-07-03

**Improved tag editing UI**

- Replaced comma-separated tag input with chip-based editing: add and remove tags one at a time
- Existing tags appear as suggestions you can add with a click
- Apply tags to multiple selected items at once in Bookmarks and Related Items
- When multiple items are selected, shared tags are shown together and can be removed from all at once

# Vestibulet v1.0.4 2026-07-02

### Fixes

- **Improved Slack current-item detection** — When a Slack channel is open, the Related Items panel now correctly detects and matches its URL. Release builds also prompt for Accessibility permission when needed.
- **Per-column tag filtering in Related Items** — Tag filters now apply only to the focused column (Library, Related Items, or Candidates), not all columns at once.

# Vestibulet v1.0.3 2026-07-01

### Improvements

**Settings window follows the active workspace**
- The settings window now opens on the currently active desktop (Space), consistent with folder bookmarks, related items, and the main shelf.
- Window position and size continue to be saved and restored.

**Mini Shelf (egress) default**
- In Settings → Mini Shelf (egress), **Keyboard egress** is now enabled by default for new installations and when using **Restore defaults**.

**Finder intake behavior (“Notification only”)**
- Fixed an issue where the shelf window could still appear when **After adding from Finder** was set to **Notification only**.
- This applies only to Finder-driven intake via:
  - Finder Service / Quick Action (“Add to Vestibulet Shelf”)
  - The global shortcut for sending Finder selection to the shelf
- Intake via temporary shelves (edge drop, mini drop, etc.) is **not** affected and keeps its existing behavior.

# Vestibulet v1.0.2 2026-07-01

**Fixed ESC key behavior for the temporary shelf**

Fixed an issue where pressing ESC while the temporary shelf was visible during a drag did not dismiss the shelf and instead sent the key event to Finder (often canceling the drag).

- Pressing ESC while the temporary shelf is visible now dismisses only the shelf; the drag continues
- Works for edge, hold-to-show, and modifier-triggered temporary shelves
- After dismissing with ESC, the temporary shelf stays hidden for the rest of that drag (resets when you release the mouse button)

*Requires Accessibility permission (System Settings → Privacy & Security → Accessibility).*

# Vestibulet v1.0.1 2026-06-30

**Windows now open on the current workspace (Space)**

- The shelf, Related Items, and Locations windows now appear on the Space you're currently on when reopened, instead of switching back to the Space where they were last closed.
- Each window's position and size are preserved exactly as before — only the workspace follows you to the active Space.

# Vestibulet v1.0.0 2026-06-30

This is the first release of Vestibulet.
You can use the basic features for temporarily storing files and text while dragging, Finder integration, history management, and organizing frequently used items in a unified library.

## Highlights
- Drag-and-drop shelf for temporarily holding files and text
- Shelf access from the screen edge, near the cursor, or via keyboard shortcuts
- File actions such as copying paths, Quick Look preview, and revealing in Finder
- Unified library for files, folders, web pages, and app-related items
- Navigation through related items
