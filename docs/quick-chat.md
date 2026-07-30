# Quick chat

**Quick chat** starts a conversation from the Projects screen without opening
or attaching it to a user project. It does not load project instructions or
project memory, and it is excluded from project cards, recent conversations,
global conversation/artifact search, usage history, and Feishu/WeChat routing.

Use the back button labelled **Close and discard quick chat** to leave. Wisp
stops the conversation and its language runtimes, deletes its database
records, and removes its temporary workspace. Project navigation, run,
research graph, delegation, and terminal controls are not exposed in this
mode. Any stale quick chats left by an app or system crash are removed on the
next launch.

Closing cannot undo effects deliberately created outside the temporary
workspace, such as writes on a remote server, requests sent to an external
service, or an item explicitly copied into the global Library.

## Manual smoke test

1. On Projects, select **Quick chat** without opening a project.
2. Send a message and confirm the sidebar says the chat is not attached to a
   project and does not expose project navigation.
3. Select **Close and discard quick chat** and confirm Projects reappears.
4. Start another quick chat and confirm the previous transcript is absent.

## 中文说明

在项目首页点击**随手一聊**，无需打开或绑定任何用户项目。该会话不会加载项目指令或项目记忆，也不会进入项目卡片、最近会话、全局会话/产物搜索、用量历史或飞书/微信的会话路由。

点击侧栏的**关闭并销毁随手一聊**后，Wisp 会停止本次会话及其语言运行时，并删除数据库记录和临时工作区。此模式不提供项目导航、运行任务、研究图谱、Agent 委派或终端入口。若应用或系统异常退出，遗留内容会在下次启动时清理。

关闭无法撤销临时工作区之外已经发生的外部副作用，例如远端服务器写入、已发送的外部服务请求，或你主动复制到全局收藏库的内容。
