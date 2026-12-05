# IP Phone · 局域网对讲与聊天

在两台电脑上打开 IP Phone，输入对方的局域网 IPv4 地址，就能邀请对方语音通话、给对方留一段录音，或打开独立的文字聊天窗口。每个桌面客户端都内置接收服务，两端运行同一个程序即可。

[快速开始](#快速开始) · [拨号通话](#拨号通话) · [音频消息](#音频消息) · [在线聊天](#在线聊天) · [网络与排查](#网络与排查) · [源码导览](#源码导览)

![IP Phone 主界面，左侧填写目标 IP 并选择通信方式，右侧显示消息记录](docs/screenshots/home.png)

## 快速开始

准备两台网络互通的电脑，各安装带 `javac` 的 JDK。文字聊天只需要网络，语音通话需要麦克风和扬声器或耳机。以下命令适用于 Windows PowerShell，本次使用 OpenJDK 18.0.2 编译运行。

**1. 获取源码**　已有本地仓库时，直接在仓库根目录打开 PowerShell，进入第 2 步。

```powershell
git clone https://github.com/Garris-13/IPPhone.git
cd IPPhone
```

**2. 编译并启动桌面客户端**　把界面图片与编译后的视图类放在同一目录，程序就能加载首页图标和背景。

```powershell
New-Item -ItemType Directory -Force out | Out-Null
$sources = (Get-ChildItem src -Recurse -Filter *.java).FullName
javac -encoding UTF-8 -d out $sources
Copy-Item src/view/*.png out/view/
java -cp out IPPhone
```

后续启动只需在仓库根目录运行 `java -cp out IPPhone`。桌面端入口是 [src/IPPhone.java](src/IPPhone.java)。两台电脑都使用此入口，另行启动 `IPPhoneServer` 会与桌面端争用 TCP 8081。

**3. 建立第一次连接**　在电脑 B 的首页查看「本地IP」。在电脑 A 的「目标IP」中填入该地址，点击「在线聊天」，然后在 B 上接受邀请。两端出现聊天窗口后即可发送第一条消息。

## 拨号通话

1. 输入对方 IP，将「通信方式」设为「拨号通话」，点击「连接」。主叫端会先检查麦克风，再进入拨号等待页；等待期间可以取消。
2. 被叫端会看到带有来源 IP 的来电提示，可以接听或拒绝。接通后，双方通过 UDP 传输 8 kHz、16 位、单声道音频。
3. 通话页显示连接和音频接收状态。点击静音按钮可暂停发送自己的声音，再点一次可恢复。任一方都可以结束通话。

![收到本机回环测试端的拨号请求后，客户端弹出接听或拒绝的确认框](docs/screenshots/incoming-call.png)

## 音频消息

适合对方客户端在线、但双方不方便实时通话的场景。接收方收到的是可稍后播放的 WAV 文件。

1. 填写目标 IP，选择「音频消息」。底部会出现「开始录音」，原来的「连接」按钮会切换为「发送消息」。
2. 点击「开始录音」，说完后点击「停止录音」。看到「录音完成，点击发送」后，点击「发送消息」。
3. 对方收到文件后会看到弹窗。录音保存在**接收端启动目录**的 `received_audio_messages/` 下，文件名带有接收时间，可用本地播放器打开。

![音频消息模式，录音状态提示点击开始录音，底部显示开始录音和发送消息按钮](docs/screenshots/voice-message.png)

## 在线聊天

「在线聊天」有独立入口，无需切换通信方式。对方接受邀请后，聊天窗口顶部显示双方 IP 和连接状态，中间的消息区按时间排列对话。输入文字后按 **Enter** 或点击「发送」，点击「关闭聊天」可结束会话并通知对方。

![运行中的聊天窗口，回环测试端发来询问，桌面客户端回复收到了](docs/screenshots/chat.png)

*截图来自 Windows 上运行的 Swing 客户端。来电提示和文字对话由本机回环测试端触发，已验证拒接应答及双向文字收发。音频消息图展示录音前的界面；本次未验证两台实体设备间的录音传输和通话音质。*

## 网络与排查

| 功能 | 接收端口 | 作用 |
| --- | --- | --- |
| 拨号与挂断 | TCP 8081 | 发送来电请求、接听或拒绝应答及结束通话信令 |
| 实时语音 | UDP 9091 | 通话期间接收对方的音频数据 |
| 音频消息 | TCP 8182 | 接收录音文件名、大小和 WAV 内容 |
| 在线聊天 | TCP 8283 | 接收聊天邀请、文字消息和关闭通知 |

- **连接不到对方**　核对两台电脑实际可互访的 IPv4 地址。安装 VPN 或虚拟网卡时，首页可能显示其他网卡的地址。检查接收端防火墙是否允许对应功能的入站流量。首页「诊断」可查看聊天服务状态；已有目标地址时还会测试对方的 TCP 8283。
- **首页刚打开就显示「已停止」**　程序启动时已尝试开启接收服务，首页初始标签可能尚未同步。请先看启动终端的端口日志。首页服务器开关控制通话和音频消息两项，聊天监听单独运行。
- **端口已监听，却收不到来电或录音**　当前实现先启动接收线程，再设置运行标志。线程可能提前退出，导致端口仍被占用、请求却无人处理。本次回环测试曾遇到这一现象。可重启客户端再试；检查实现时从 [ServerController.startServer](src/controller/ServerController.java) 入手。
- **文字正常，语音无声**　文字和语音使用不同端口。确认两端的 UDP 9091 可达，检查系统录音权限、输入输出设备和通话页的静音状态。

## 源码导览

| 位置 | 从这里可以看到什么 |
| --- | --- |
| [src/IPPhone.java](src/IPPhone.java) | 桌面入口，创建模型、视图与控制器，装配首页、拨号页和通话页 |
| [src/view/](src/view/) | Swing 窗口、按钮与消息区，以及背景和图标资源 |
| [CallController.java](src/controller/CallController.java) | 将界面操作连接到拨号、录音、聊天邀请和挂断流程 |
| [AudioController.java](src/controller/AudioController.java) | 麦克风检测、录音、音频文件发送与实时语音收发 |
| [ServerController.java](src/controller/ServerController.java) · [ChatController.java](src/controller/ChatController.java) | 前者接收来电与音频文件，后者维护文字聊天会话 |
| [src/model/](src/model/) | 通话状态、网络连接和音频格式 |
