# v3.0 (20261215) 正式发布

UnifyRemoteManager 3.0 全新改版。配合 Radmin Viewer、RealVNC Viewer、MsTSC（微软远程桌面）、
TigerVNC、TightVNC、UltraVNC、RustDesk 使用，一台电脑统管七种远程工具。

## 本版更新

- **七种远控统一管理**：新增 TigerVNC / TightVNC / UltraVNC 三种，一条记录对应一种远程工具
- **开机自动连接**：常用服务器加入自动连接清单，开机后窗口自动开好
- **断线自动重连**：断开后按 1/2/4/8/16/32/60 秒退避自动重连，可逐台开关
- **多窗口层叠与平铺**：一键层叠 / 平铺铺满所有屏幕，不跨屏幕接缝
- **会话总览面板**：一块屏看全部连接状态与历史统计
- **免费版分层**：试用结束后不激活仍可用（前 10 条记录 + 基础功能），不强制付费
- **老用户免费升级**：v2.0 已激活用户可直接升级 v3.0

## 延续能力

- 双击记录自动连接、自动登录、自动解锁（远端锁屏直达桌面）
- 先锁后解（LockThenUnlock）、批量扫描（F5，超时 5 秒）
- 三种视图 + 树状目录、CSV 记录存储
- AES-256-CBC 密码加密，启动自动升级旧版 RC4 数据
- 三主题、多语言，免重启切换

## 下载

| 你所在的位置 | 推荐下载源 |
|---|---|
| 中国大陆 | Gitee 发行版 https://gitee.com/patton88/unifyremotemanager/releases |
| 其他地区 | 本仓库 Releases 附件 |

| 文件 | 大小 |
|---|---|
| UnifyRemoteManager-v3.0.0.1-20261215.rar | 约 58 MB |

校验值：

```
MD5    6db8d26974f1d1afffcb57b922bb46fa
SHA256 eff7f58c68b60706c1a8f44af0d29efa659954fc3b95336dc3010cdd51cccff2
```

## 系统要求

- 64 位 Windows 7 / 8 / 8.1 / 10 / 11，及相应 Windows Server
- 以管理员权限运行
- 远程客户端（Radmin / RealVNC / MsTSC / TigerVNC / TightVNC / UltraVNC / RustDesk）需自行部署

## 安装

解压到任意目录（建议避开 `Program Files`，避免记录文件写入失败），双击
`UnifyRemoteManager.exe` 运行。帮助文档在程序内按 **F1** 查看。

## 授权

- 15 天全功能试用；试用结束后未激活进入免费版（前 10 条 + 基础功能）
- 激活后可管理不限数量被控设备，授权永久有效（含 v3.x 更新）
- v2.0 已激活用户免费升级
- 激活方式：状态栏授权标签 → 复制机器码 → https://www.unifyrm.cn/ 获取激活码

## 历史版本

- [v2.0（20261015）](release-notes-v2.0-20261015.md)
