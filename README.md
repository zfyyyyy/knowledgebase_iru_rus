# 机器人知识库 · IRU RUS

记录机器人项目怎样跑起来、实验结果怎样复现，以及调试时遇到的问题怎样解决。

[写作与上传规范](AGENTS.md) · [项目模板](templates/project.md) · [笔记模板](templates/note.md) · [笔记示例](examples/nav2-map.md)

## 项目与笔记

| 类型 | 适合记录什么 | 从哪里开始 |
| --- | --- | --- |
| 项目 | 可复现的实验或系统，如 PID 调参、视觉识别或自主导航 | 复制[项目模板](templates/project.md)到 `projects/<项目名>/README.md` |
| 知识笔记 | 一个可以单独回答的问题，如怎样确认导航加载了哪张图 | 复制[笔记模板](templates/note.md)到 `notes/<主题名>/README.md` |

项目通常从“背景”和“快速开始”写起，后续标题按实际功能安排。控制项目可以接着写“参考轨迹、控制器、误差分析”。涉及 SLAM 或 Nav2 时，可选用[建图与导航章节](templates/navigation.md)。

### 项目索引

- [两轮差速车控制实验](projects/differential-drive-control-lab/README.md) · [English](projects/differential-drive-control-lab/README.en.md) · ROS 2 Jazzy / Gazebo Sim 8 · 轮速 PID、六种 Gazebo 跟踪入口与 MTTP 离线规划的参数对照。新增 [LQR](projects/differential-drive-control-lab/lqr.md) 与 [TVLQR](projects/differential-drive-control-lab/tvlqr.md) 权重实验，含 30 段 Gazebo 实录。

### 笔记索引

写法示例 · [为什么刚保存了地图，Nav2 还在用原来的那张？](examples/nav2-map.md)
<!-- 正式笔记每条写成 - [问题](notes/目录名/README.md) · 一句话结论。保留上面的写法示例。 -->

## 交给 AI 整理

把下面这段话和源码、实验记录或截图一起交给 AI，替换书名号里的主题即可。

> 请把《本次主题》整理并上传到 GitHub 仓库 [zfyyyyy/knowledgebase_iru_rus](https://github.com/zfyyyyy/knowledgebase_iru_rus)。先读仓库根目录的 [AGENTS.md](AGENTS.md)，查找已有条目，再按项目或笔记模板整理。把实际验证过的结果和待验证项分开写，更新首页索引，检查命令和链接，上传后给我条目链接和提交记录。

项目的章节和演示排版参考 [Robot Programming 中文 README](https://github.com/p20030920p/Robot-Programming/blob/main/README.zh-CN.md)。
