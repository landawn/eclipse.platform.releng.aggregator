• ## What changed

  The Windows Eclipse SDK main window now uses an IntelliJ-style compact header:

  [Application icon] [☰] [existing Eclipse toolbar …] [drag space] [perspectives] [—] [□] [×]

  The menu contents and commands are unchanged. Only their presentation changed:

  - The native Windows title bar is removed.
  - The traditional horizontal Eclipse menu bar is removed.
  - The main menu appears as a popup opened from a hamburger button.
  - The menu, toolbar, perspective controls, and window controls share one row.
  - Custom minimize, maximize/restore, and close buttons replace the native title-bar buttons.
  - Empty header areas can drag the window.
  - Double-clicking draggable header space toggles maximize/restore.
  - Dragging a maximized window restores it while preserving the cursor’s relative position.
  - Alt+\ opens the compact main menu.
  - Alt+F4 closes the window.

  The behavior is limited to:

  - SWT platform win32
  - Main workbench model window with element ID IDEWindow

  Dialogs, secondary windows, macOS, and Linux continue using the standard SWT window layout.

  ## Why these changes were needed

  Eclipse normally places its UI in separate vertical layers:

  Windows title bar
  Eclipse menu bar
  Eclipse toolbar
  Editor area

  IntelliJ compact mode combines these into one client-rendered header row.

  Achieving that required changes at three levels:

  1. Create the main SWT shell without the Windows title bar.
  2. Move the main menu from a native menu bar into a popup attached to a hamburger button.
  3. Add replacement window controls and window-drag behavior to Eclipse’s top trim.

  ## How it works

  The startup sequence is now:

  1. WBWRenderer detects a Windows IDEWindow.
  2. It creates the shell with SWT.RESIZE instead of SWT.SHELL_TRIM.
  3. WorkbenchWindow inserts a compact-menu MToolControl at the beginning of the top trim.
  4. It inserts a window-controls MToolControl at the end.
  5. The original Eclipse menu model is rendered as an SWT popup menu.
  6. Clicking the application icon or hamburger button displays that popup.
  7. The existing Eclipse toolbar and perspective controls remain between the compact controls.
  8. Shared mouse listeners make the appropriate header areas draggable.

  ## Changed files

  Eight source files were changed: five existing files and three new files.

  ### 1. MenuManagerRenderer.java — modified

  eclipse.platform.ui/bundles/org.eclipse.e4.ui.workbench.renderers.swt/src/org/eclipse/e4/ui/workbench/renderers/swt/MenuManagerRenderer.java:405

  Changes:

  - Detects that the menu model is owned by an MWindow, even when its SWT widget is now a popup menu.
  - Sets menuBar=true for contribution processing based on the model hierarchy rather than the SWT menu style.
  - Preserves normal top-level menu contribution handling, grouping, visibility, and command population.
  - Updated the copyright year to 2026.

  Why:

  The compact menu uses SWT.POP_UP, but semantically it is still Eclipse’s main menu. Without this change, Eclipse
  could process its contributions as an ordinary context menu.

  ### 2. WBWRenderer.java — modified

  eclipse.platform.ui/bundles/org.eclipse.e4.ui.workbench.renderers.swt/src/org/eclipse/e4/ui/workbench/renderers/swt/WBWRenderer.java:100

  Changes:

  - Added the main-window identifier:

  private static final String IDE_WINDOW_ID = "IDEWindow";

  - Added the Windows activation check:

  return "win32".equals(SWT.getPlatform())
          && IDE_WINDOW_ID.equals(window.getElementId());

  - For the matching main window, changed the default SWT shell style from:

  SWT.SHELL_TRIM

  to:

  SWT.RESIZE

  - Explicit style overrides continue taking precedence.
  - Other windows continue using SWT.SHELL_TRIM.
  - Updated the copyright year to 2026.

  Why:

  SWT.SHELL_TRIM requests the native Windows title bar and its controls. Using only SWT.RESIZE keeps the resizable
  frame while allowing Eclipse to render the entire compact header inside the client area.

  ### 3. WorkbenchWindow.java — modified

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/WorkbenchWindow.java:219

  This is the main integration point.

  Changes:

  - Added IDs for the two new model controls:

  org.eclipse.ui.compact.mainMenu
  org.eclipse.ui.compact.windowControls

  - Added contribution URIs that instantiate:

  CompactMainMenuControl
  CompactWindowControls

  - Added the Windows IDEWindow compact-mode condition.

  #### Menu creation

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/WorkbenchWindow.java:859

  Previously, the menu was created directly under the shell and installed using:

  shell.setMenuBar(menu);

  For compact mode it now:

  - Finds or renders the compact menu tool control.
  - Uses that control as the menu’s SWT parent.
  - Creates the main menu as a popup.
  - Avoids calling shell.setMenuBar().

  Standard windows still use the original native menu-bar path.

  #### Top-trim controls

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/WorkbenchWindow.java:1042

  - Inserts the compact menu control at index 0, placing it at the left side of the toolbar row.

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/WorkbenchWindow.java:1101

  - Adds the custom window controls at the end of the top trim.
  - Only adds them when the compact layout is active and the shell has no native SWT.TITLE.

  #### Visibility

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/WorkbenchWindow.java:3011

  The top trim now remains visible in compact mode even when the user hides the regular toolbar:

  topTrim.setVisible(isToolbarVisible() || useCompactWindowHeader());

  This prevents the menu and window controls from disappearing with the toolbar.

  - Updated the copyright year to 2026.

  ### 4. CompactMainMenuControl.java — new

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/CompactMainMenuControl.java:25

  Provides the left side of the compact header.

  It creates:

  - An application-icon button when the shell has an icon.
  - A hamburger ☰ button.
  - A popup-menu position directly below the hamburger button.

  Interactions:

  - Clicking the hamburger opens the main menu.
  - Clicking the application icon also opens the main menu.
  - Alt+\ opens the menu.
  - Alt+F4 closes the shell.
  - The display-level keyboard filter is removed when the toolbar is disposed.
  - The surrounding parent is registered as a draggable header region.

  ### 5. CompactWindowControls.java — new

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/CompactWindowControls.java:25

  Provides the right side of the compact header.

  It creates:

  - Minimize button: —
  - Maximize button: □
  - Restore button: ❐
  - Close button: ×

  Behavior:

  - Minimize calls shell.setMinimized(true).
  - Maximize toggles shell.setMaximized(...).
  - Close calls shell.close().
  - The maximize button switches between maximize and restore symbols/tooltips when the shell changes size.
  - The resize listener is removed when the toolbar is disposed.
  - Adds drag support to the control’s parent and the perspective spacer.

  ### 6. CompactWindowHeader.java — new

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/CompactWindowHeader.java:19

  Shared implementation for custom title-bar behavior.

  It provides:

  - Mouse-down tracking of the initial cursor and window positions.
  - Mouse-move handling while the left button remains pressed.
  - Normal window dragging.
  - Double-click maximize/restore.
  - Restore-on-drag for maximized windows.
  - Horizontal cursor-ratio preservation during restore.
  - Duplicate-listener prevention through an SWT control data key.
  - Per-control drag state reset on mouse release.

  ### 7. WorkbenchMessages.java — modified

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/WorkbenchMessages.java:36

  Added localized message fields for:

  - Close
  - Main menu
  - Maximize
  - Minimize
  - Restore

  These are used as tooltips by the compact-header controls.

  The copyright year was also updated to 2026.

  ### 8. messages.properties — modified

  eclipse.platform.ui/bundles/org.eclipse.ui.workbench/eclipseui/org/eclipse/ui/internal/messages.properties:1055

  Added the corresponding English strings:

  CompactWindowHeader_close=Close
  CompactWindowHeader_mainMenu=Main Menu (Alt+\\)
  CompactWindowHeader_maximize=Maximize
  CompactWindowHeader_minimize=Minimize
  CompactWindowHeader_restore=Restore

  ## Build requirement

  No build configuration file has been modified. However, this checkout’s parent POM currently contains:

  <tycho.baseline.replace>all</tycho.baseline.replace>

  That setting causes Tycho to replace the locally modified bundles with baseline JARs because their bundle versions
  have not changed.

  For local builds, disable replacement:

  mvn clean verify "-DskipTests=true" "-Dtycho.baseline.replace=none" "-T1C"

  Alternatively, add this to .mvn/maven.config:

  -Dtycho.baseline.replace=none

  No Eclipse preference or runtime configuration is required. -clean -clearPersistedState is recommended for the
  first launch of the rebuilt product.