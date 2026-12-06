# 多层附加动画

[返回 Wiki 首页](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki)

把上半身动作作为附加层播放，基础动画继续驱动片段中没有关键帧的骨骼。按整根骨骼选择优先级最高的附加层。同优先级最近播放者胜出，随后应用脚本骨骼控制。

| 方法 | 作用 |
| --- | --- |
| `play(layer, animation[, priority[, transitionTicks]])` | 单次播放。 |
| `loop(layer, animation[, priority[, transitionTicks]])` | 循环播放。 |
| `stop(layer)` / `stop()` | 立即停止一层或全部附加层。 |

`layer` 是脚本自定义的层名，`animation` 是当前模型 `.animation.json` 中 `animations` 下的完整键。优先级和过渡时长默认均为 `0`，过渡以 tick 计。重复播放同名层会从头开始，每个 NPC 最多记录 16 个层名，可用 `stop(layer)` 释放名额。

制作局部动作时，只给需要控制的骨骼打关键帧。腿部的零值关键帧也会让附加层取得该骨骼的控制。高优先级动作结束后，低优先级循环可从当前进度接回。

[查看移动中瞄准与攻击的完整脚本](https://github.com/Sweda666/CNPC_MoreGeckoSupport/wiki/Script-Examples#移动中瞄准和攻击)

[查看播放方法的重载](https://sweda666.github.io/CNPC_MoreGeckoSupport/sweda/cnpc_moregeckosupport/api/GeckoScriptApi.html#play(java.lang.String,java.lang.String,int,int))
