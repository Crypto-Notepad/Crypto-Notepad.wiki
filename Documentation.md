## Hotkeys

### Action with files ###

| Shortcut | Description |
| ------ | ------ |
| Ctrl + N | Create new file |
| Ctrl + O | Open new file |
| Ctrl + S | Save opened file |
| Ctrl + Shift + S | Save opened file with choose location |

### App hotkeys ###
| Shortcut | Description |
| ------ | ------ |
| F1 | Open website with documentation|
| Ctrl + Q | Exit app |
| Ctrl + Alt + K | Open change key window |
| Ctrl + L | Lock app|
| Ctrl + Alt + S | Open settings window|
| Ctrl + F | Open search panel |
| Ctrl + T | Always on Top |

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

## Links detection
### Patterns
`www.sigmanor.net`<br>
`http://sigmanor.net`<br>
`mailto:sigmanor@pm.me`

## Settings file
All setting are stored in `CryptoNotepad.settings` file. It will be created after first launch, and will be stored near the executable file. 

## Settings

### Application

| Parameter | Description |
| ------ | ------ |
| Auto lock on minimize | Enable/disable auto-lock app on minimize |
| Auto check updates | Enable/disable automatic check for updates at startup |
| Main menu | Enable/disable main menu |
| Menu icons | Enable icons in the main menu |
| Minimize to tray | Hide app to system tray on window minimized |
| Close to tray | Hide app to system tray on app closing |
| Single instance | Allow only a single instance of app to be running |

### Toolbar

| Parameter | Description |
| ------ | ------ |
| Background color | Set toolbar background color |
| Visible  | Set toolbar visibility |
| Border  | Set toolbar border style |
| Old icons  | Enable old toolbar icons (before v1.4.0) |
| Close button  | Show close toolbar button |

### Status Panel

| Parameter | Description |
| ------ | ------ |
| Background color | Set status panel background color |
| Font color | Set status panel font color |
| Visible | Set status panel visibility |

### Search Panel

| Parameter | Description |
| ------ | ------ |
| Background color | Set search panel background color |
| Font color | Set search panel font color |
| Border  | Set search panel border style |

###  Editor

| Parameter | Description |
| ------ | ------ |
| Font color | Editor font color |
| Background color | Editor background color |
| Insert key | Enable/Disable **Ins** key functionality|
| Padding-left | Set the size of the left padding |
| Open links with | Set the hotkey for open the links |
| Border  | Set the editor border style |
| Font | Editor font style |

### Encryption

| Parameter | Description |
| ------ | ------ |
| Hash algorithm | Can be either SHA1/SHA256/SHA384/SHA512/MD5 |
| Key size | Can be either 128/192/256 |
| Password iterations | How many times the algorithm is executed on the text |

### Integration
| Parameter | Description |
| ------ | ------ |
| Integrate with windows context menu | Add app shortcuts to Windows explorer’s context menu |
| Associate with *.cnp files | Associate app with the *.cnp files |
| Show in "Send to" menu | Add app shortcut in "Send to" menu |

### FAQ
* Where is the tab support? Why [#4](https://github.com/Crypto-Notepad/Crypto-Notepad/issues/4) issue does not implementing for a very long time?
<br>`The project was originally planned without the tabs support, and at this stage of development, it is very difficult to implement this feature. Therefore, the development of this feature has been suspended so far.`
* Why updates is so infrequently?
<br>`At this development stage app works well, has rich functionality, and does not have critical bugs or functions that must be implemented ASAP. Therefore, there is no need to release updates often.`
* I can not decrypt previously encrypted files. Can you help me?
<br>`First of all, I do not give any guarantees that your encrypted files will not corrupt. Maybe you changed some parameters in Encryption tab, maybe you catched some rare bug, in any case, it will be difficult for me to help you. But you can create an issue, and I'll see what I can do.`
* I have performance issues when editing the big files
<br>`Yes, it's a known issue on big files edit. You can disable status panel in settings, it's can solve the performance problems. `

## Screenshots

![main windows](https://i.imgur.com/xc68Gs0.png)<br>
![settings windows](https://i.imgur.com/Ay3cWD6.png)<br>
![settings windows](https://i.imgur.com/OyRuTBr.png)
![settings windows](https://i.imgur.com/qM8H5xj.png)<br>
![about windows](https://i.imgur.com/1BBNfkQ.png)
