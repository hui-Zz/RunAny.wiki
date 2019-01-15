# RunAny快速启动软件方式
## <a name="menuCategoryRun">【分类菜单启动】</a> 就跟五笔打字一样高效方便，3键直达
（如键盘左上角Esc键下方的重音符键<kbd>\`</kbd>为热键）：

- <kbd>\`</kbd><kbd>w</kbd><kbd>w</kbd>就是启动『work工作』分类下的Word
- <kbd>\`</kbd><kbd>a</kbd><kbd>w</kbd>就是启动『app常用』分类下的Wiz
- <kbd>\`</kbd><kbd>f</kbd><kbd>w</kbd>就是启动『file文件』分类下的WinRAR

<img src="https://raw.githubusercontent.com/hui-Zz/RunAny/master/help/RunAny%E6%BC%94%E7%A4%BA.gif" alt="RunAny演示" style="max-width:50%;">

---

## <a name="menuHotKeyRun">【全局热键启动】</a>在别名最末尾添加<kbd>Tab</kbd>制表符+热键
（热键格式参考AHK写法:^代表<kbd>Ctrl</kbd> !代表<kbd>Alt</kbd> #代表<kbd>Win</kbd>+代表<kbd>Shift</kbd>）
如下：
1. 按 <kbd>Alt</kbd>+<kbd>b</kbd>一键百度、谷歌
2. 按 <kbd>Win</kbd>+<kbd>z</kbd>一键翻译选中文字
3. 按 <kbd>Alt</kbd>+<kbd>z</kbd>启动或激活浏览器
```ini
百度(&B)	!b|https://www.baidu.com/s?wd=
翻译(&F)	#z|http://translate.google.cn/#auto/zh-CN/
浏览器(&Z)	!z|chrome.exe
```
> [了解更多AHK热键写法文档](https://wyagd001.github.io/zh-cn/docs/Hotkeys.htm)

---

## <a name="menuHotStringRun">【热字符串启动】</a>

+ 热字符串：`冒号:` + 选项 + `冒号:` + 热字符，写在菜单别名后面末尾里，例如：`QQ:*X:#QQ|QQ.exe`
+ 选项说明：`星号*`代表无需按结束按键(回车Tab等)，`大写X`代表动态执行而不是当作短语输出字符
+ `#QQ`代表任何情况下(屏蔽RunAny程序列表除外)先按<kbd>#</kbd>再按<kbd>Q</kbd><kbd>Q</kbd>，就会直接运行QQ！
+ 输出短语：`:*X:hg@|hui0.0713@gmail.com;`在任何地方按<kbd>h</kbd><kbd>g</kbd><kbd>@</kbd>即可快捷输出邮箱地址！
+ **（注意：井号#可以为任意打字不常用字符，避免聊天时误按了几下QQ就运行QQ了！！）**
> 透明启动情况：`_:数字`依然在别名末尾，热字符在其前面，如：`Sublime:*X:@sub_:88|sublime_text.exe`

---

# RunAny选中文件快捷功能 
## <a name="selectFileMenu">【文件后缀菜单】</a>

**不同后缀不同菜单：** 在分类/目录名后加 `|`和后缀，选中不同文件出不同菜单

如：`-影音(&Video)|avi mkv mp4 rm rmvb flv wmv swf` 
选中视频文件按<kbd>\`</kbd>只弹出`影音(&Video)`分类内容，多款播放软件选择使用
> (如果后缀菜单中只有一款软件，那选中对应后缀文件后按<kbd>\`</kbd>将一键用该软件打开文件)

<img src="https://raw.githubusercontent.com/hui-Zz/RunAny/master/help/RunAny菜单多种使用方式.gif" alt="RunAny菜单多种使用方式">

---

# RunAny选中文字快捷功能
## <a name="selectTextOneKey">【一键快捷功能】</a>

如果选中的文字就是网址，那按<kbd>\`</kbd>直接会在浏览器打开。

如果是文件夹目录、文件路径、磁力链接，一样一键打开，**就是这么高效！**

<img src="https://raw.githubusercontent.com/hui-Zz/RunAny/master/help/RunAny一键直达功能.gif" alt="RunAny一键直达功能">

RunAny一键公式计算：

<img src="https://raw.githubusercontent.com/hui-Zz/RunAny/master/help/RunAny公式计算.gif" alt="RunAny公式计算">
