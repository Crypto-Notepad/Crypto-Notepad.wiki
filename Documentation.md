## Main window
Main interface similar to default windows notepad. For open/save file and other actions you can use menu, toolbar or hotkeys.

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

### Usage
To open the link just left-click while holding down the `Shift` button on keyboard

## Settings file
All setting are stored in `CryptoNotepad.settings` file. It will be created after first launch, and will be stored near the executable file. 

## Settings

### Main // Editor
| Parameter | Description |
| ------ | ------ |
| Font name | Editor font |
| Font size | Editor font size |
| Font color | Editor font color |
| Background color | Editor background color |
| Highlights color | Color used to highlight text while searching in the editor|
| Insert key | Enable/Disable **Ins** key functionality|

### Main // Line Numbers
| Parameter | Description |
| ------ | ------ |
| Visible | Show/Hide line numbers in editor|
| Background color | Set up background color of line number panel|
| Font color | Set up font color of line number panel|
| Show border lines | Display borders across line number panel ![](https://i.imgur.com/sJ41swG.png)|
| Border lines color | Set up border line color|
| Border lines style | Set up border line style, eg Solid/Dash/Dot/DashDot/DashDotDot|
| Show grid lines | Display grid lines ![](https://i.imgur.com/iDe1Re6.png)|
| Grid lines color | Set up grid line color|
| Grid lines style | Set up grid line style, eg Solid/Dash/Dot/DashDot/DashDotDot|

### Application

| Parameter | Description |
| ------ | ------ |
| Auto lock on minimize | Enable/disable auto-lock app on minimize |
| Auto check updates | Enable/disable automatic check for updates at startup |
| Auto save on lock | Enable/disable auto-saving file on lock |
| Chameleon toolbar | Make toolbar color like editor background color |
| Show toolbar | Show/hide toolbar under the main menu |
| Menu icons | Enable icons in main menu |

### Integration
| Parameter | Description |
| ------ | ------ |
| Integrate with windows context menu | Add app shortcuts to Windows explorer’s context menu |
| Associate with *.cnp files | Associate app with the *.cnp files |
| Show in "Send to" menu | Add app shortcut in "Send to" menu |

### Encryption

| Parameter | Description |
| ------ | ------ |
| Hash algorithm | Can be either SHA1/SHA256/SHA384/SHA512/MD5 |
| Key size | Can be either 128/192/256 |
| Password iterations | How many times the algorithm is executed on the text |

### FAQ
* Where is the tab support? Why [#4](https://github.com/Crypto-Notepad/Crypto-Notepad/issues/4) issue does not implementing for a very long time?
<br>`The project was originally planned without the tabs support, and at this stage of development, it is very difficult to implement this feature. Therefore, the development of this feature has been suspended so far.`
* Why updates is so infrequently?
<br>`At this development stage app works well, has rich functionality, and does not have critical bugs or functions that must be implemented ASAP. Therefore, there is no need to release updates frequently.`
* I can not decrypt previously encrypted files. Can you help me?
<br>`First of all, I do not give any guarantees that your encrypted files will not corrupt. Maybe you changed some parameters in Encryption tab, maybe you catched some rare bug, in any case, it will be difficult for me to help you. But you can create an issue, and I'll see what can be done.`

## Screenshots

![main windows](https://i.imgur.com/6Ru5yPS.png)<br>
![about windows](https://i.imgur.com/F9ymmnd.png)<br>
![settings windows](https://i.imgur.com/7Ly3gzn.png)
