# 模型渲染与关键帧

[返回 Wiki 首页](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki)

## 负尺寸立方体描边

Blockbench 的反面描边模型可用负尺寸立方体制作外壳。本模组修正负尺寸立方体的贴图 UV，并对检测到该类立方体的 CNPC-Gecko-Addon NPC 模型启用背面剔除。普通 NPC 模型继续使用双面渲染。描边剔除默认开启，可在 `config/cnpc_moregeckosupport-common.toml` 中调整 `enableOutlineCulling`。

## 自发光遮罩

在基础贴图同一资源目录添加带 `_glowmask` 后缀的 PNG 即可。例如基础贴图是 `guard.png`，就添加 `guard_glowmask.png`，用透明背景保留需要发光的像素。支持 Addon 的 NPC 模型与方块模型。发光像素以全亮度绘制，效果仅作用于贴图。

## 声音与粒子关键帧

- 在 Gecko 动画的声音关键帧中填写已注册的声音 ID，例如 `minecraft:entity.player.levelup`。
- 在粒子关键帧的 `effect` 中填写 Minecraft 粒子，例如 `minecraft:flame`。NPC 的粒子出现在实体包围盒的中部，方块模型的粒子出现在方块中心。
- 声音与粒子在客户端播放。需要改变游戏状态的逻辑应放在服务端 NPC 脚本事件中。
