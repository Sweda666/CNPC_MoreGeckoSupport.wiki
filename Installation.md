# 安装与兼容

[返回 Wiki 首页](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki)

| 组件 | 对应版本 |
| --- | --- |
| Java | `17` |
| Minecraft | `1.20.1` |
| Forge | `47.4.22` |
| CustomNPCs GBPort Unofficial | `1.20.1.20260711` |
| CNPC-Gecko-Addon | `1.20.1-1.0.14` |
| GeckoLib Forge | `1.20.1-4.8.4` |

1. 从 [Release](https://github.com/Sweda666/CNPC_MoreGeckoSupport/releases) 下载 `cnpc_moregeckosupport-<版本>.jar`。
2. 将本模组及三个依赖模组放入 Forge 实例的 `mods/`。联机时让客户端与服务端使用相同版本。
3. 在 CustomNPCs 中给 NPC 选择 CNPC-Gecko-Addon 的 Gecko 模型，再在 NPC 脚本编辑器中选择 JavaScript。
4. 按 [脚本示例](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki/Script-Examples) 加入一个 `interact` 脚本，将示例骨骼名换成模型中的实际名称后右键 NPC。

启动报错时先核对三个依赖的版本。脚本执行后姿势未变化时，确认 NPC 选中了 Gecko 模型，并检查 `.geo.json` 中的骨骼名大小写。

从 `0.2.4` 升级时，先移除旧 JAR，再更新客户端与服务端。旧版改过的描边选项可迁移到 `config/cnpc_moregeckosupport-common.toml`。
