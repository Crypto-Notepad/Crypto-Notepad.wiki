>This guide is the most complete one. If you still have any questions or suggestions, please contact me in any way convenient for you.

## Encryption
Since **v2.0.0** files are encrypted with **AES-256**, and the encryption key is made from your password with **Argon2id**, which makes guessing the password very slow. The app also checks that the file wasn't damaged or changed by someone. There is nothing to configure: everything that is needed to open a file, except the password and the key file, is stored in the file.

### Files saved by versions older than 2.0.0
* They can still be opened. When you save or lock such a file, it is converted to the new format, and the app tells you about it once.
* Versions older than 2.0.0 can't open files in the new format. They show **Invalid key!** even if the password is right, so update the app on all your computers.
* If you changed the parameters in **Settings > Encryption** in an older version, the same parameters are needed to open the files saved with them.

### Key file
Since **v2.0.0** a file can be protected with a password and a key file together. Without the same key file the password is not enough to open it.

* Any file up to 100 MB can be a key file, for example a photo, except empty files and ***.cnp** files. The app only reads it.
* To add it, press **...** in the **Key file** field when you set a password for a new file, or in the **Change Password** window. Save the file after that.
* To remove it, press **X** in the **Change Password** window, press **Accept** and save the file.
* If you unlock a file and the key file was moved, the app asks where it is now.
* The app doesn't remember where the key file is, unless you turn it on in **Settings > Encryption**.

> Keep a copy of the key file in a safe place, and don't edit it. If it is lost or changed, the encrypted text can't be recovered.

## Password Generator
### How to open
* From the main menu: **Tools > Password Generator**.
* By using the hotkey **Ctrl+P** in main app window.
* From the window where you enter the password, or from **Change Password** window, by pressing the button ![button](https://i.imgur.com/r9T804i.png)

### Description
After opening the window, **10** passwords are automatically generated. All values that you change in this window are saved after closing it.

| Button | Description |
| ------ | ------ |
| Generate | Generates passwords, their number is taken <br>from the **Number of strings** field |
| Copy last | Copies the last generated password from the list to the clipboard |
| Copy all | Copies all generated passwords from the list to the clipboard |
| Clear | Deletes all generated passwords from the list |

### Password limits 
* **Password length** must be between **4** and **256** characters long.
* **Number of strings** must be between **1** and **1000**.
* At least one character type must be selected.


## Paste Board
Turn on **Tools > Use as Paste Board**, and every text that you copy in any app will be added to the end of the opened file. The clipboard is cleared when you turn it on. Nothing is added while the file is locked or read-only.


## Links detection
### Patterns
`www.sigmanor.net`<br>
`http://sigmanor.net`<br>
`mailto:sigmanor@pm.me`

## Settings file
All settings are stored in the `Crypto Notepad.settings` file. It's created after the first launch, and stored near the executable file.

## Settings

### General

#### Application

| Parameter | Description |
| ------ | ------ |
| Minimize to tray | Hide app to system tray on window minimize |
| Auto check updates at startup | Enable/disable automatic check for updates at startup |
| Close to tray | Hide app to system tray on app closing |
| Single instance | Allow only a single instance of app to be running |
| Tray menu | Enable tray icon with menu. |
| Open all files except *.cnp like unencrypted | Allow to open all files except *.cnp without message "Try to decrypt file?" |
| Save all files except *.cnp without encryption | Save text files without a password. Files with the *.cnp extension are always encrypted |
| Browse to the app folder when opening files | **File > Open** starts in the folder where the app is stored |
| Clear clipboard on app exit | Allow to clear clipboard on app exit |


#### Integration

| Parameter | Description |
| ------ | ------ |
| Integrate with windows context menu | Add app shortcuts to Windows explorer’s context menu |
| Associate *.cnp files with application | Associate app with the *.cnp files |
| Show in windows "Send to" menu | Add app shortcut in "Send to" context menu |

#### Auto lock

| Parameter | Description |
| ------ | ------ |
| Auto lock on minimize | Enable/disable auto-lock file on minimize |
| If the app is inactive in ... minutes | Lock the file if the app is not used for this time. Leave it empty to disable |


### Interface

#### Main menu

| Parameter | Description |
| ------ | ------ |
| Visible | Main menu visibility |
| Menu icons | Main menu icons visibility |
| Shortcut keys | Enable/Disable main menu shortcut keys |

#### Toolbar

| Parameter | Description |
| ------ | ------ |
| Background color | Toolbar background color |
| Visible  | Toolbar visibility |
| Border  | Toolbar border style |
| Old icons  | Enable old toolbar icons (before v1.4.0) |
| Close button  | Show close toolbar button |

#### Search Panel

| Parameter | Description |
| ------ | ------ |
| Background color | Search panel background color |
| Font color | Search panel font color |
| Border  | Search panel border style |

#### Status Panel

| Parameter | Description |
| ------ | ------ |
| Background color | Status panel background color |
| Font color | Status panel font color |
| Visible | Status panel visibility |
| Length | Length label visibility |
| Lines | Lines label visibility |
| Modified | Modified label visibility |
| Size | Size label visibility |
| Readonly | Readonly label visibility |
| Word Wrap | Word Wrap label visibility |
| Paste Board | Paste Board label visibility |
| Clipboard | Clipboard auto-clear progress bar |


###  Editor

| Parameter | Description |
| ------ | ------ |
| Font color | Editor font color |
| Background color | Editor background color |
| Font style | Editor font style |
| Border | Editor border style |
| Padding-left | Size of the left padding |
| Tab width | Width of the tab character, in characters |
| Open links with | Click that opens links: left mouse button, or with **Shift** or **Ctrl** |
| Insert key | Enable/Disable **Ins** key functionality |
| Clipboard auto-clear time | Clear the clipboard in this number of seconds after copying from the app. Leave it empty to disable |


### Encryption

| Parameter | Description |
| ------ | ------ |
| Remember the location of the last key file | The last used key file is selected at once when a file that needs a key file is opened. Only its location is saved in the settings. Disabled by default |

The other parameters are used only for opening files saved by versions older than **2.0.0**. They must be the same as when the file was saved, so don't change them if you never did.

| Parameter | Description |
| ------ | ------ |
| Hash algorithm | Can be either MD5/SHA1/SHA256/SHA384/SHA512 |
| Key size | Can be either 128/192/256 |
| Password iterations | How many times the algorithm is executed on the password |

## Hotkeys

### Action with files ###

| Shortcut | Description |
| ------ | ------ |
| Ctrl + N | Create new file |
| Ctrl + O | Open file |
| Ctrl + S | Save opened file |
| Ctrl + Shift + S | Save opened file with location choosing |
| Alt + Shift + S | Save & Close opened file, without closing the app |
| Ctrl + Shift + O | Open file location |
| Ctrl + Shift + D | Delete current opened file |
| Ctrl + Shift + E | Try to decrypt current opened file |

### App hotkeys ###
| Shortcut | Description |
| ------ | ------ |
| Ctrl + F1 | Open documentation |
| Ctrl + Q | Exit app |
| Ctrl + Shift + P | Change password or key file |
| Ctrl + L | Lock current file|
| Ctrl + Shift + T | Open settings window|
| Ctrl + F | Open search panel |
| Ctrl + T | Always on top |
| Ctrl + P | Password generator |
| Ctrl + U | Checking for app updates |
| Ctrl + Shift + A | Open about window |

### Editor hotkeys ###
| Shortcut | Description |
| ------ | ------ |
| Ctrl + Z | Undo changes |
| Ctrl + Y | Redo changes |
| Ctrl + X | Cut selected text|
| Ctrl + C | Copy selected text|
| Ctrl + V | Paste text from clipboard |
| Del | Delete selected text |
| Ctrl + A | Select all text |
| Ctrl + Del | Clear editor content |
| Ctrl + W | Word wrap |
| Ctrl + R | Read-only |
| Ctrl + D | Clear Clipboard |
| F5 | Insert Date/Time |


## FAQ
* `I got a warning that the app contains a virus`
<br>Crypto Notepad is an open source app. If you downloaded it from the [releases page](https://github.com/Crypto-Notepad/Crypto-Notepad/releases/latest) and see such a warning, it's a false one.

* `What encryption values do I need to use?`
<br>None, since **v2.0.0** the app uses secure values by itself. The values in the settings are only for opening files saved by older versions.
<br>In the older versions I can recommend to use these values - **Hash algorithm:** SHA256/SHA384/SHA512, **Key size:** 256, **Password iterations:** more than 2000000.
* `Where is the tab support?`
<br>The project was originally planned without the tabs support, and at this stage of development, it is very difficult to implement this feature. Therefore, the development of this feature has been suspended so far.
* `Why are updates so infrequent?`
<br>At this development stage app works well, has rich functionality, and does not have critical bugs or functions that must be implemented ASAP.
* `I can't decrypt previously encrypted files.`
<br>It depends on the message:
  * **Invalid key!** or **Invalid password or key file!** – the password or the key file is wrong. If the file was saved by a version older than **2.0.0**, maybe the parameters in the **Encryption** tab were changed after that. If you see it in an old version of the app, the file may be in the new format, so update the app.
  * **The file is damaged** – the file was changed or not fully copied. Restore it from a backup.

  A forgotten password or a lost key file can't be recovered, and I can't help with it. I do not give any guarantees that your encrypted files will not be corrupted, so keep backups.
* `I have performance issues when editing the big files`
<br>Yes, it's a known issue on big files edit. You can disable **Length** and **Lines** labels of the status panel in the settings, it can solve the performance problems.
* `What encoding is used for saving text files?`
<br>Encrypted files always use UTF-8. A plain text file is saved in the encoding it was opened with: UTF-8, UTF-16 or the default Windows encoding.
* `App freeze after drag & drop file to editor in Windows 7`
<br>This is a known issue. For now I can't debug and fix this bug, but there is a solution: you need run app in compatibility mode for Windows 7 (yes it's weird, but it's work).

## Screenshots

![main window](https://i.imgur.com/ESuq8om.png)<br>
![settings window](images/settings.png)
![encryption settings](images/settings-encryption.png)<br>
![change password window](images/change-password.png)
![enter password window](images/enter-password.png)<br>
![password generator](https://i.imgur.com/ncyfmGi.png)
