### 配置文件
```shell
# 配置文件生效 - 修改配置文件后, 关闭所有会话, 直接杀掉tmux服务, 新建会话时会重新加载配置文件
tmux kill-server
```

```shell
# 状态栏前景色/背景色
set -g status-style "bg=black, fg=yellow"

# 状态栏当前窗口名称的样式
set -wg window-status-current-style "bg=red" 
```

```shell
# 设置窗口起始序号(下标从1开始)
set -g base-index 1 
```

### 基础概念
+ 各种模式(命令模式/...)
+ 会话, 解释下会话在tmux是什么层级的存在(一个会话包含多个窗口,一个窗口包含多个面板？)

### 基础快捷键
```
# 窗口(window)
ctrl+b c   : 创建窗口
ctrl d     : 关闭当前窗口
ctrl+b 0~9 : 切换到指定窗口
ctrl+b w   : 打开窗口列表(用于窗口切换)
ctrl+b ,   : 重命名窗口
ctrl+b f   : 根据输入的窗口名快速切换到指定窗口(用的比较少，常用于不同session间快速切换)
```

```
# 面板(pane)
ctrl+b " : 当前面板上下分割
ctrl+b % : 当前面板左右分割
ctrl+b z : 最大化当前面板，再重复输入后恢复原样
ctrl+b ! : 将当前面板移动到新窗口打开
ctrl+b q : 显示面板编号, 在编号消失前输入对应的数字可切换到对应的面板, 在面板较多时比较有用。
ctrl+b { : 前移当前面板，面板按照编号顺序前移，很少用到。
ctrl+b } : 后移当前面板，面板按照编号顺序后移，很少用到。
```

### 会话管理
```shell
# 列出所有session
tmux ls

# 恢复/加载session
tmux at -t 会话名

# 关闭session
tmux kill-session -t 会话名
```
```shell
# 相关快捷键
ctrl+b d: 分离当前会话(相当于保存会话并退出tmux)
ctrl+b s: 列出所有会话(用于在不同会话间的切换)
ctrl+b $: 重命名当前会话
ctrl+b :new 建立新会话(进入命令模式，输入new，回车建立新会话)
```

### 常见问题
+ MobaXterm tmux 如何支持鼠标滑轮滚屏？(而不是使用ctrl+b [, ctrl+b [)
```shell
set -g mouse on
set -g terminal-overrides 'xterm*:smcup@:rmcup@'
```
