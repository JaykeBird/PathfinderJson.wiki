For version 1.1, [keyboard shortcut support](https://github.com/JaykeBird/PathfinderJson/wiki/Keyboard-Shortcuts) is being added to PathfinderJSON. By pressing the appropriate keys on the keyboard at the same time, you can execute commands from the menus, without needing to click on anything.

The keyboard shortcut support feature was added by using the keyboard shortcut module from my other program, Shine Calendar. Shine Calendar's keyboard shortcut module included the ability to edit and save customizations to an XML file. PathfinderJSON does not (currently) contain an in-app way to edit customizations, but it can read customized keyboard shortcuts from a well-formatted XML file.

This page acts as a guide to create such an XML file.

## XML File Location

The XML file must be located in PathfinderJson's AppData folder. This can be accessed by pressing the 'Windows' and 'R' keys on your keyboard at the same time, and then typing in "%appdata%\PathfinderJson" and pressing Enter. This should open up the folder where PathfinderJson stores its settings. (If you got an error stating that Windows cannot find it, make sure you've ran PathfinderJson at least once.)

In this folder, you can create or place a file named "keyboard.xml".

**Note**: When this XML file is present, PathfinderJson will always try to read from the file, and will not load the default keyboard shortcuts in the app. You can have PathfinderJson revert to loading the default shortcuts by deleting or renaming the file. (However, in all cases, the JSON editor shortcuts in the Edit menu will always work.)

## XML File Contents

The file should be arranged as such:

```xml
<?xml version="1.0"?>
<shortcuts>
    <ks comb="Ctrl" keyid="N" methodid="New" />
    <!-- additional shortcuts here -->
</shortcuts>
```

Each keyboard shortcut must be in its own element, such as the `ks` element above. The actual names of the elements don't matter (it can be `ks` or `shortcut` or whatever), as long as they contain a `comb`, `keyid`, and `methodid` attribute. These attributes are explained below:

### Keyboard combinations (`comb`)

For the `comb` attribute, it must have one of the following values. This determines what modifier keys (Ctrl, Shift, and Alt) must be held to activate this shortcut. In a "Ctrl+N" shortcut, this is the "Ctrl" portion.

```
None
Ctrl
Alt
Shift
AltShift
CtrlAlt
CtrlShift
CtrlAltShift
```

### Activating key (`keyid`)

For the `keyid` attribute, it must have the name of the actual key which must be finally pressed to activate this shortcut. In a "Ctrl+N" shortcut, this is the "N" portion.

Most key values are as you'd expect, such as `P` for the P key, `Home` for the Home key, and so on. However, there are a couple outliers: the number keys above the letters are identified as `D1` through `D0` (`D1`, `D2`, `D3`, etc.), the number keys on the number pad are identified as `NumPad1` through `NumPad0` (`NumPad1`, `NumPad2`, etc.), and a number of the punctuation keys have the phrase Oem precede them (i.e. `OemPeriod`, `OemSemicolon`, `OemPlus`). For the full list of acceptable key names, please refer to [this list from Microsoft's website](https://docs.microsoft.com/en-us/dotnet/api/system.windows.input.key?view=netcore-3.1).

It may take a little bit of experimenting to figure out the exact text to put in to get the key you want, if you're not using the letter keys, number keys, or function keys.

### Method Id (`methodid`)

The final part is inputting the actual command you want to run when you activate that shortcut. Please refer to the table below to determine which command you're looking for.

## Method Ids for the Menu Items

| Menu Item                                        | Method ID         |
|--------------------------------------------------|-------------------|
| File > New                                       | New |
| File > New Window                                | NewWindow |
| File > Open                                      | Open |
| File > Recent Files > Clear Recent File List     | RecentClear |
| File > Close                                     | Close |
| File > Save                                      | Save |
| File > Save As                                   | SaveAs |
| File > Reload File                               | Revert |
| File > Indent JSON Data                          | Indent |
| File > Exit                                      | Exit |
| Edit > Undo                                      | Undo |
| Edit > Redo                                      | Redo |
| Edit > Copy                                      | Copy |
| Edit > Cut                                       | Cut |
| Edit > Paste                                     | Paste |
| Edit > Select All                                | SelectAll |
| Edit > Delete                                    | Delete |
| Edit > Word Wrap                                 | WordWrap |
| Edit > Find                                      | Find |
| Calculate > Update Calculations                  | Update |
| Calculate > Change Totals with Updates *         | UpdateTotals |
| Calculate > Calculate Armor Class with Updates * | UpdateAc |
| Calculate > Auto Update Modifiers *              | AutoUpdate |
| View > Continuous Scroll View                    | Scroll |
| View > Tabbed Sheet View                         | Tabs |
| View > Raw JSON View                             | RawJson |
| View > Show Toolbar                              | Toolbar |
| View > Color Scheme                              | Colors |
| View > Use High Contrast                         | HighContrast |
| View > Filename in Titlebar                      | Filename |
| Tools > Dice Roller                              | DiceRoll |
| Tools > Text Editor Font                         | EditorFont |
| Tools > Options                                  | Options |
| Help > View on GitHub                            | Github |
| Help > Feedback/Issues                           | Feedback |
| Help > Check for Updates                         | CheckUpdates |
| Help > Auto Check on Startup                     | AutoCheck |
| Help > About                                     | About |

**Note**: * Prior to version 1.1.2, these items in the Calculate menu cannot be accessed/controlled via keyboard shortcuts. Starting in version 1.1.2 and later, they can be accessed like any other menu item.

## Example File

This contains PathfinderJson's default keyboard shortcuts, written out to a file. You can use this as an example or basis for your own file.

```xml
<?xml version="1.0" encoding="utf-8"?>
<shortcuts>
  <ks comb="Ctrl" keyid="N" methodid="New" />
  <ks comb="CtrlShift" keyid="N" methodid="NewWindow" />
  <ks comb="Ctrl" keyid="O" methodid="Open" />
  <ks comb="Ctrl" keyid="W" methodid="Close" />
  <ks comb="Ctrl" keyid="S" methodid="Save" />
  <ks comb="None" keyid="F12" methodid="SaveAs" />
  <ks comb="CtrlAlt" keyid="S" methodid="SaveAs" />
  <!-- The Raw JSON text editor itself handles the Edit menu's keyboard shortcuts. -->
  <ks comb="None" keyid="F5" methodid="Update" />
  <ks comb="Ctrl" keyid="K" methodid="Update" />
  <ks comb="Ctrl" keyid="E" methodid="RawJson" />
  <ks comb="Ctrl" keyid="D1" methodid="Scroll" />
  <ks comb="Ctrl" keyid="D2" methodid="Tabs" />
  <ks comb="Ctrl" keyid="D3" methodid="RawJson" />
  <ks comb="None" keyid="F8" methodid="Toolbar" />
  <ks comb="CtrlAlt" keyid="F1" methodid="About" />
  <ks comb="Ctrl" keyid="F1" methodid="Feedback" />
</shortcuts>
```