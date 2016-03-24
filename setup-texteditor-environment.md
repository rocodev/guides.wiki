## 設置編輯器

### Sublime Text

下載位址：<http://www.sublimetext.com/>

2 或 3 都可以

#### 安裝 Package Control

<http://wbond.net/sublime_packages/package_control/installation>

之後可以透過 `Cmd` + `Shift` + `p` 叫出來選單。

#### Package Control

`Cmd` + `Shift` + `p` -> `Install ...`

#### Tab size

Sublime Text 設定, Settings - User => 

```
{
  "ensure_newline_at_eof_on_save": true,
  "tab_size": 2,
  "show_full_path": true,
  "translate_tabs_to_spaces": true,
  "trim_trailing_white_space_on_save": true
}
```
設定完成，即可：

* 自動把 tab 轉成 2 個半型空白
* 自動砍掉多餘的行尾空白 (trailing space)
* 自動在檔案最後一行加上換行
* 顯示完整路徑名稱

## 必裝 Submlime Text2 套件

### 自動對 Ruby 縮排 

* [BeautifyRuby](https://github.com/CraigWilliams/BeautifyRuby)

`Ctrl` + `Cmd` + `k` 自動對 Ruby 縮排 

### 自動顯示 git diff 

* [GitGutter](https://github.com/jisaacks/GitGutter)

### html.erb 快速鍵

* [ERB-Sublime-Snippets](https://github.com/matthewrobertson/ERB-Sublime-Snippets)

或是 sdlong 修改版的

* [ERB-Sublime-Snippets](https://github.com/sdlong/ERB-Sublime-Snippets)

### Solarized 佈景

`Cmd` + `Shift` + `p` -> `Install ...`

選擇 Solarized Theme 佈景安裝。再透過 `Preferences` -> `Color Scheme`，換成 Solarize 布景

### 在終端機上直接呼叫 Sublime 開指定的檔案 / 資料夾

* [sublime 2](http://sdlong.logdown.com/posts/175877)

指令: 

用 bash: (底下是一整行的指令，只是被網頁斷行)

- `echo "alias subl="\"/Applications/Sublime\\ Text\\ 2 .app/Contents/SharedSupport/bin/subl\""" >> ~/.bashrc` 

用 zsh: (底下是一整行的指令，只是被網頁斷行)

- `echo "alias subl="\"/Applications/Sublime\\ Text\\ 2.app/Contents/SharedSupport/bin/subl\""" >> ~/.zshrc`

* [sublime 3](https://www.sublimetext.com/docs/3/osx_command_line.html)

指令: 

用 bash: (底下是一整行的指令，只是被網頁斷行)

- `echo "alias subl="\"/Applications/Sublime\\ Text.app/Contents/SharedSupport/bin/subl\""" >> ~/.bashrc`

用 zsh: (底下是一整行的指令，只是被網頁斷行)

- `echo "alias subl="\"/Applications/Sublime\\ Text.app/Contents/SharedSupport/bin/subl\""" >> ~/.bashrc`

然後重開終端機即可使用