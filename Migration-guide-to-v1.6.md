After update from **v1.5.1** (and from earlier versions) to **v1.6.x** all settings will be lost. But you can open the *`Crypto Notepad.settings`* file after update, and copy the necessary parameters. 

Old parameters starts from a capital letter, and new parameters start with a small letter (except *`<HashAlgorithm>`*, *`<KeySize>`*, *`<PasswordIterations>`* these parameters was unchanged). 

For example, the old parameter that was used to store the background color of the editor, was called *`<RichBackColor>`* and in **v1.6** it's called *`<editorBackColor>`*. So you can just copy value from old parameter, if needed. Do it only when app is closed. 

Later I will post here some parameters with description (not all, because some of them was completely removed from app)

| Old name | New name | Description |
| ------ | ------ | ------ |
| RichBackColor | editorBackColor | Editor background color |
| RichForeColor | editroFontColor | Editor fonr color |
| ... | ... | ... |