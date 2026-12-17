# v2.0 (20261015) 正式发布

UnifyRemoteManager 首个正式发布版本。配合 Radmin Viewer、RealVNC Viewer、MsTSC（微软远程桌面）、
RustDesk 使用，一台电脑统管四类远程工具。

## 本版包含

- **四类远控统一管理**：一条记录对应一种远程工具，自动调用正确的客户端
- **一键自动登录**：双击记录即自动连接并完成登录信息输入
- **远端自动解锁**：连接后自动定位远端登录界面密码框并解锁，直达桌面
- **先锁后解（LockThenUnlock）**：尽量避免明文密码外露，用完一键快速锁屏
- **批量扫描**：按 IP + 端口做 TCP 连通性探测（超时 5 秒），在线/离线一眼可辨
- **三种视图 + 树状目录**：列表 / 图标 / 详情自由切换
- **AES-256-CBC 密码加密**，启动时自动升级旧版 RC4 数据
- **三主题、多语言**：外置语言文件，免重启切换
- **CSV 记录存储**：支持批量导入导出、备份与迁移

## 下载

程序包不在本仓库分发，请从 Gitee 发行版获取：<https://gitee.com/patton88/unifyremotemanager/releases>

| 文件 | 大小 |
|---|---|
| UnifyRemoteManager-v2.0-20261015.rar | 约 51 MB |

校验值：

```
MD5    40a54f06dc0994347dfff8da2fcb68f4
SHA256 ac1f6466424a9e5ab27fb8bb5930baecd09c0ceff72a96db19178d5f762bc4db
```

## 系统要求

- 64 位 Windows 7 / 8 / 8.1 / 10 / 11，及相应 Windows Server
- 以管理员权限运行
- 远程客户端（Radmin / RealVNC / MsTSC / RustDesk）需自行部署

## 安装

解压到任意目录（建议避开 `Program Files`，避免记录文件写入失败），双击
`UnifyRemoteManager.exe` 运行。帮助文档在程序内按 **F1** 查看。

## 授权

- 15 天全功能试用，未激活时最多连接前 10 条记录
- 1 台运维电脑对应 1 个机器码，激活后可管理不限数量的被控设备
- 授权永久有效，含 v2.x 系列更新
- 授权页：<https://www.unifyrm.cn/>

## 反馈

- QQ 群：935846194
- 邮箱：153248043@qq.com
- Gitee 下载（使用说明与更新）：<https://gitee.com/patton88/unifyremotemanager>
