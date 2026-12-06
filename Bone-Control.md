# 骨骼控制

[返回 Wiki 首页](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki)

在 NPC 事件中用 `event.npc.gecko()` 获取短调用入口。`event.npc` 上的 `setGeckoBoneRotation` 等长方法也可继续使用，搜索签名时按调用对象选择页面。

[GeckoScriptApi 简写方法](https://sweda666.github.io/CNPC_MoreGeckoSupport/sweda/cnpc_moregeckosupport/api/GeckoScriptApi.html) · [CustomNpc 扩展方法](https://sweda666.github.io/CNPC_MoreGeckoSupport/sweda/cnpc_moregeckosupport/api/CustomNpc.html)

| 方法 | 作用及单位 |
| --- | --- |
| `rot` / `rotAdd` | 覆盖或叠加局部旋转，单位为度。 |
| `pos` / `posAdd` | 覆盖或叠加局部位移，缩放前 16 模型单位为一格。 |
| `scale` / `scaleAdd` | 覆盖各轴缩放系数或在动画的系数上做加法。`scale(bone, factor)` 设置等比缩放。 |
| `lookAt` | 可传世界坐标，或传同世界实体并取它在调用时的眼睛位置。 |
| `clearRot` / `clearPos` / `clearScale` | 清除指定骨骼的一个通道。`clear()` 清除该 NPC 的全部骨骼控制。 |

三轴变换和 `lookAt` 可追加 `transitionTicks`，也可以追加 `transitionTicks, resetOnAnimationChange, durationTicks`。默认 `0, true, 0`，即立即生效、基础动画变化时重置、不设时间上限。持续时间包含过渡时间，20 tick 通常约为 1 秒。同一骨骼的同一通道以最后一次设置为准。

```js
function interact(event) {
    var geo = event.npc.gecko();
    geo.rotAdd("right_arm", 30, 0, 0, 4, false, 24);
}
```

此例在基础姿势上增加局部 X 轴 30 度旋转，过渡用 4 tick，从调用起 24 tick 后释放控制。请把 `right_arm` 换成模型的骨骼名。
