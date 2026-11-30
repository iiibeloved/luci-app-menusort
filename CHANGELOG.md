# Changelog

## v1.0.6

- 修复：PassWall 等用变量 `appname` 注册的服务菜单未被扫描，导致完全不参与排序。
- 修复：部分菜单 JSON（如 `luci-app-samba4.json`、`zz-samba4-label.json`）没有 `order` 字段时无法写入排序值；现在缺字段会自动插入。
- 修复：同一应用被多个文件重复定义（如 `lucky`、`samba4`）时被写入不同序号；现在按 app 归并，所有定义文件统一写入同一 order。
- 修复：`samba4` 显示名被 `zz-samba4-label.json` 覆盖为“网络共享++”，但别名表缺失导致被误排进英文组；新增 `samba4=网络共享++`。
- 修复：中英混排标题（如 `Docker 管理器`、`DDNSTO 远程控制`、`eMMC健康检测`）被误判为中文组；现在按标题首字符判定，英文/数字开头归英文组。
- 修复：Lua 控制器中 `{ "admin", "services", "lucky" }` 这类带空格写法匹配不到，导致 order 未更新。
- 改进：排序结果稳定可重复，连续执行不会漂移。
