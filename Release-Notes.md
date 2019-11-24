## v1.6.4 (unreleased yet)
* `added` Able to get (copy to clipboard) debug info by clicking to app version in **About** window.
* `added` Сopy all generated passwords.
* `added` Сopy last generated password in list.
* `added` Able to specify the number of generated passwords [1-1000].
* `improved` App now correctly working on systems with **.NET Framework v4.6.1** and higher.
* `improved` Added title icon to the **Change key** window.
* `improved` Remembering parameters in **Password generator** window.
* `improved` Dialog window **Delete file?** now placed in the center of the main window.
* `improved` Minor design changes in **About** window.
* `fixed` Bug with incorrect file name when creating a new file.


## v1.6.3 (2019-11-11)
* `added` Password generator [#42](https://github.com/Sigmanor/Crypto-Notepad/issues/42) (requires [.net framework 4.7.2](https://www.microsoft.com/en-US/download/details.aspx?id=55167))
* `fixed` Invalid file name on new file create [#45](https://github.com/Sigmanor/Crypto-Notepad/issues/45)
* `fixed` New files don't saving when **Save As** & **Save** clicking [#46](https://github.com/Sigmanor/Crypto-Notepad/issues/46)
* `fixed` Bug when did not appear save dialog on app close.

## v1.6.2 (2019-11-10)
* `improved` Update dialog window now is centered parent.
* `improved` In **Encryption** settings tab, was added hint that contain recommended encryption values.
* `fixed` Fixed bug with wrong text position in title bar when **Save As**.
* `fixed` Fixed bug with wrong message in status panel when new version is available.

## v1.6.1 (2019-11-09)
* `added` Able to hide single labels in the **Status panel**.
* `improved` Swapped the app name and the file name in the window title.
* `fixed` Fixed performance issues on large values of **Password iterations** [#43](https://github.com/Sigmanor/Crypto-Notepad/issues/43)
* `fixed` Bug when file size and modified date does not calculated.
* `fixed` Invisible **Save file?** dialog window on app closing.
* `fixed` Bug with file saving on app closing.


## v1.6.0 (2019-11-06)
* `added` Disabled whole word selection with mouse in editor [#29](https://github.com/Sigmanor/Crypto-Notepad/issues/29)
* `added` Remembering value of the **Right-to-Left** setting [#30](https://github.com/Sigmanor/Crypto-Notepad/issues/30)
* `added` Status panel in the bottom of window [#31](https://github.com/Sigmanor/Crypto-Notepad/issues/31)
* `added` Customize left-padding in the editor [#32](https://github.com/Sigmanor/Crypto-Notepad/issues/32)
* `added` Optional old icons in **Toolbar** [#34](https://github.com/Sigmanor/Crypto-Notepad/issues/34)
* `added` Hide app to tray (while minimize or closing) [#35](https://github.com/Sigmanor/Crypto-Notepad/issues/35)
* `added` Able to make app window always on top of all other windows [#36](https://github.com/Sigmanor/Crypto-Notepad/issues/36)
* `added` Single Instance [#37](https://github.com/Sigmanor/Crypto-Notepad/issues/37)
* `added` Message on first launch to let the user enable/disable auto-update [#39](https://github.com/Sigmanor/Crypto-Notepad/issues/39)
* `added` Encrypt/decrypt all file formats [#40](https://github.com/Sigmanor/Crypto-Notepad/issues/40)
* `added` Save file and close it, without closing the app [#41](https://github.com/Sigmanor/Crypto-Notepad/issues/41)
* `added` Optional border around the editor.
* `added` Placeholders for text fields with passwords.
* `added` Able to hide **Close button** in toolbar.
* `added` Border settings for **Search panel**.
* `added` Optional hide main menu.
* `improved` Completely changed navigation and design of **Settings** window  [#33](https://github.com/Sigmanor/Crypto-Notepad/issues/33)
* `improved` Changed **Auto lock on minimize** function.
* `improved` All fonts are brought to a single style (except the **About** window).
* `improved` Minor design changes in **About** window.
* `improved` Changed error sounds while changing the encryption key.
* `improved` Changed timeout for **Key was successfully changed** message.
* `improved` Disabled system sounds in text fields while **Enter** key pressing.
* `improved` Changed icons for **Change Key** and **Enter Key** windows.
* `improved` New style for **Lock** function.
* `fixed` Added missing information message when connection is lost while checking the updates [#28](https://github.com/Sigmanor/Crypto-Notepad/issues/28)
* `fixed` Fixed always red color of status message in **Change Key** window. Now it's green when key changed successfully, and red when failed.
* `fixed` Bug when the file save window did not close.
* `fixed` App crashes when PC is locked.
* `removed` Completely removed line numbers, due lack of performance and stability of this feature.
* `dev` All names leaded to a single style.
* `dev` Removed "Debug" from the main menu (still available on Ctrl+Space shortcut).

## v1.5.1 (2019-08-30)
* `added` Notification in window title bar when file saved.
* `fixed` Bug with scrolling down in editor [#26](https://github.com/Sigmanor/Crypto-Notepad/issues/26)
* `fixed` Text glitches in editor after file saving [#27](https://github.com/Sigmanor/Crypto-Notepad/issues/27)

## v1.5.0 (2019-08-28)
* `added` Drag & Drop file on executable to open it [#19](https://github.com/Sigmanor/Crypto-Notepad/issues/19)
* `added` Line numbers panel in editor [#23](https://github.com/Sigmanor/Crypto-Notepad/issues/23)
* `added` Saving in settings **Custom colors** values from color picker [#24](https://github.com/Sigmanor/Crypto-Notepad/issues/24)
* `added` Able to disable functionality of **Insert** keyboard button [#25](https://github.com/Sigmanor/Crypto-Notepad/issues/25)
* `added` **TAB** button functionality in editor.
* `improved` Text search. Now it more like in windows notepad.
* `improved` Minor design changes.
* `fixed` Wrong behavior after try to close app [#22](https://github.com/Sigmanor/Crypto-Notepad/issues/22)
* `fixed` Bug with incorrect file name.
* `fixed` Many minor bugs. Added new bugs (not on purpose).
* `dev` Migrated to **Visual Studio Community 2019**.
* `dev` Removed unused code.
* `dev` Added new string for **Debug**.


## v1.4.0 (2019-01-08)
* `added` **Redo** function in the editor.
* `added` New icons (http://p.yusukekamiyamane.com/)
* `added` Icons in the main menu (optional).
* `added` Able to make toolbar color like editor background color.
* `fixed` Vertical scroll bar position shifted [#17](https://github.com/Sigmanor/Crypto-Notepad/issues/17)
* `fixed` **Right-to-left readin** work incorrect [#18](https://github.com/Sigmanor/Crypto-Notepad/issues/18)
* `fixed` **Change Key** and **Lock** toolbar icons was inactive.
* `fixed` Returned missing backward compatibility for decryption with custom salt.
* `fixed` Issue when file name on Save/Open was incorrect or empty.
* `improved` **Undo** function for editor.
* `improved` **Settings** window.
* `dev` Added debug menu.
* `dev` Source code now is more readable.
* `dev` All elements and variables now have more clear names (no more **button1** **textBox2** names and etc).
* `dev` Сhanged work logic of most functions.
* `dev` Project was moved to own [company](https://github.com/Crypto-Notepad)
* `dev` Updater was moved to own [repo](https://github.com/Crypto-Notepad/Updater) 
* `dev` Simplified some variables.


## v1.3.0 (2018-12-20)
* `added` Optional integration with windows context menu [#11](https://github.com/Sigmanor/Crypto-Notepad/issues/11) [#12](https://github.com/Sigmanor/Crypto-Notepad/issues/12)
* `fixed` Empty filename while saving existing file or creating a new.
* `fixed` Incorrect work of the **Auto save on lock** function.
* `fixed` Strange behavior after opening a file [#13](https://github.com/Sigmanor/Crypto-Notepad/issues/13)
* `fixed` Critical bug after file saving [#14](https://github.com/Sigmanor/Crypto-Notepad/issues/14)
* `improved` Eye icon ![eye icon](https://i.imgur.com/5iz4oCx.png) behavior. 
* `improved` Encryption key now can't be empty.
* `improved` When you open a new file, filename is always empty.
* `improved` Minor design changes in **Settings** and **Change Key** windows.
* `improved` Logic of the **Associate with .cnp files** function.

_Thank for help to - [h5p9sl](https://github.com/h5p9sl)_

**Important. If you using the `Associate with *.cnp files` after this update you need to re-enable this function.**

## v1.2.0 (2018-12-08)
* `added` Program now randomizes 64-byte-long salt when saving files (by default).
* `added` Encryption key now encrypts when not in use.
* `added` Use RijindaelManaged.GenerateIV method instead of manually generating random IV. 
* `added` Backward compatibility for older files without metadata.
* `fixed` Minor bug fixes.
* `improved` Minor design changes.

_Thank for help to - [h5p9sl](https://github.com/h5p9sl)_

## v1.1.3 (2018-11-24)
* `added`  Randomized initialization vectors.
* `added` Salt now stored as metadata. 
* `fixed` Minor grammar mistakes.

_Thank for help to - [h5p9sl](https://github.com/h5p9sl)_

**Important. If you can't open previously encrypted file, just decrypt it in older version, and encrypt in new version, sorry for the trouble.**

## v1.1.2 (2018-02-17)
* `fixed` Text cursor (caret) is changing position on file saving [#8](https://github.com/Sigmanor/Crypto-Notepad/issues/8)

## v1.1.1 (2017-05-31)
* `fixed` Overflow during arithmetical operation [#6](https://github.com/Sigmanor/Crypto-Notepad/issues/6)

## v1.1.0 (2017-02-10)
* `added`  Drag and Drop support. [#2](https://github.com/Sigmanor/Crypto-Notepad/issues/2)
* `added`  Highlight URLs and mailto: links. (Hold SHIFT key to open links) [#3](https://github.com/Sigmanor/Crypto-Notepad/issues/3)
* `added`  Auto save on lock.
* `improved` Text selection behavior was changed.

## v1.0.0 (2016-01-28)
* `added` Displaying filename in title bar.
* `added]` Saving the window state.
* `added` Able to open files of all formats.
* `improved` Text change detection.
* `improved` Search panel was redesigned.
* `fixed` Fixed bug with empty filename.
* `fixed` Fixed bug with the search panel.
* `fixed` Various bug fixes and improvements.
* `removed` Status panel.

## v0.6.2 (2016-01-23)
* `added` Saving the caret position in editor.
* `improved` Changed the messages priority on the first launch.
* `removed` Invalid link from about window.

## v0.6.1 (2016-01-22)
* `fixed` Bug with changing the encryption key.
* `fixed` Typos.

## v0.6.0 (2016-01-22)
* `added` Release notes link in updater.
* `added` Auto-lock editor on windows minimize.
* `added` Lock icon on toolbar.
* `added`  App file extension was changed to *.cnp
* `fixed` Bug fixes and performance improvements.
* `improved` **Open file** function was reworked.

## v0.5.0 (2016-01-15)
* `added` Checking for update and auto-update app.
* `added` New icon for app.
* `fixed` Minor bug fixes.
* `improved` Redesigned **About/Enter Key/Change Key** windows.

## v0.4.1 (2016-01-12)
* `fixed`  Bug while saving the settings.

## v0.4.0 (2016-01-11)
* `added` Warning message while open `Encrypt/Decrypt` tab in Settings.
* `added` **Reset to default** button in settings window.
* `added` Toolbar with icons.
* `added` Able to close toolbar.
* `added` New show/hide password icons.
* `improved` About window.

## v0.3.0 (2016-01-09)
* `improved` All Message Boxes placed in the middle of the parent forms.
* `fixed`  Bug with closing **Enter Key** window.

## v0.2.0 (2016-01-07)
* `added` New icon for **show password**
* `added` Able to change opened file encryption key.
* `added` About window.
* `fixed` Small bug fixes.

## v0.1.0 (2016-01-06)
* `dev` First public release.