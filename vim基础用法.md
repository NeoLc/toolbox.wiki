### 基本操作
```shell
# 文本替换
:s/vim/vim123/g     - 忽略大小写
:s/vim\C/vim123/g   - 大小写敏感(\C)
```

### 多文件操作
```shell
# vim中打开新文件
:e ../somefile

# vim中查看当前已打开的文件
:ls

# vim选择某个文件打开
:bn    - n可以是1、2、3、4、5等文件编号
:b#    - 切换到上一个打开的文件
:b TAB - 通过tab键不断切换已打开的文件

# 保存当前vim会话
:mksession ~/today.ses - 保存会话
:vim -S ~/today.ses     - 加载会话
```

### 多窗口操作
```shell
# vim已打开
ctrl-w + s : 水平分割窗口 
ctrl-w + v : 垂直分割窗口
ctrl-w + w : 不同窗口间切换
ctrl-w + q : 关闭当前窗口
ctrl-w + o : 关闭除当前窗口外所有窗口
```