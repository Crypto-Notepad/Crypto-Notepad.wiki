After update to **v1.6.0** all settings will be lost. But you still can open *`Crypto Notepad.settings`* file after update, and copy necessary parameters. 

Old parameters starts from capital letter, new parameters start with a small letter (exept *`<HashAlgorithm>`*, *`<KeySize>`*, *`<PasswordIterations>`* these parameters was unchanged). 

For example, the old parameter that was used to store the background color of the editor, was called *`<RichBackColor>`* and in **v1.6.0** it's called *`<editorBackColor>`*. So you can just simple copy value from old parameter, if needed. Do it only when app closed. 

Later I will post some parameters with description, for easy use. Not all parameters will be presented here, because some of them was completely deleted.

| Old name | New name | Description |
| ------ | ------ | ------ |
| RichBackColor | editorBackColor | Editor background color |
| RichForeColor | editroFontColor | Editor fonr color |
| ... | ... | ... |