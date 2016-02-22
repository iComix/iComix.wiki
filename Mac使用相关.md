### 无法使用更新的iCloud账号登录系统
打开`系统偏好设置`，进入`用户与群组`，选中对应账户，右键`高级选项`，更改`Apple ID`即可更改为以其他iCloud账户登录系统。
### 旋转屏幕
同时按住`Option`和`Command`按钮，然后点击系统偏好设置中的`显示器`，即可出现旋转的设置选项。
### 使用快捷键打开第三方程序
使用`Automator`，新建`服务`,双击打开`应用程序`……最后保存即可；
然后打开自定义快捷键界面，选择`服务`，在`通用`下就可以找到新建的服务，按照正常方法设置对应快捷键即可。
### 切换是否显示隐藏文件夹
打开`终端`，使用如下命令选择显示或者隐藏

```shell
defaults write com.apple.finder AppleShowAllFiles -bool true
defaults write com.apple.finder AppleShowAllFiles -bool false
```
