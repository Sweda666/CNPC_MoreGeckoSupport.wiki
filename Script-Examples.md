# 脚本示例

[返回 Wiki 首页](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki)

在 NPC 脚本编辑器中选择 JavaScript。以下片段可独立使用。将骨骼名和动画键换成当前 Gecko 模型中的实际名称。

## 右键时看向玩家

```js
function interact(event) {
    event.npc.gecko().lookAt("head", event.player, 5, false, 40);
}
```

头骨在 5 tick 内转向玩家点击瞬间的眼睛坐标，40 tick 后释放。需要提前恢复时可调用 `event.npc.gecko().clearRot("head")`。

## 保留原动画并短暂抬臂

```js
function interact(event) {
    var geo = event.npc.gecko();
    geo.rotAdd("right_arm", 30, 0, 0, 4, false, 24);
    geo.posAdd("right_arm", 0, 2, 0, 4, false, 24);
}
```

旋转和位移分别叠加在原动画上。两个通道均在 4 tick 内完成过渡，从调用起 24 tick 后释放。

## 移动中瞄准和攻击

```js
function init(event) {
    event.npc.gecko().loop("aim", "animation.upper_aim", 50, 4);
}

function interact(event) {
    event.npc.gecko().play("attack", "animation.upper_attack", 100);
}
```

让两段附加动作只包含上半身的关键帧，双腿即可继续播放行走动画。优先级 `100` 的攻击层临时接管与瞄准层重叠的骨骼。要提前结束攻击，可调用 `event.npc.gecko().stop("attack")`。
