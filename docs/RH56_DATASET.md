# RH56 数据语义与训练视图

## 观测与动作

| 字段 | 内容 |
| --- | --- |
| `observation.images.workspace` | 工作台RGB图像及源帧时间 |
| `observation.images.wrist` | 腕部RGB图像及源帧时间 |
| `observation.state` | 12维：JAKA六关节实测位置＋RH56六主动通道实测位置 |
| `action` | 12维：JAKA已接受关节目标＋RH56六通道绝对目标 |
| `observation.force` | RH56六通道 `FORCE_ACT` 原始值与有效性、年龄、来源 |

RH56后六维固定顺序为 `index, middle, ring, pinky, thumb_close, thumb_lateral`。原始协议顺序在驱动边界转换，数据视图保留原生绝对目标；六个手部主动通道与仿真模型的12个关节分别表述。标准ACT使用双RGB和12维状态；力观测保留在数据中，独立力视图通过mask表达有效性。

`state`是测量，`action`是目标。手臂动作的 `accepted`／`held_rejected` 状态与目标来源均随记录保存，便于区分正常下发和拒绝后的保持。

## 因果对齐

采集槽位以主机单调时钟排序，保留图像、手臂、手部各自的来源时间；导出时检查源时间不晚于对应样本时刻，结合新鲜度和质量标记筛选。相机源帧编号用于核对图像与记录匹配。原始行、视频和元数据保持不变，逻辑任务分段通过manifest表达。

多任务长录制分为独立逻辑轨迹，移除人工复位和任务外静止区间，保留完整接近、抓取、搬运、放置与松手。动作窗口不跨越逻辑轨迹边界；尾部重复最后动作并设置padding mask。

## 固定任务配置

[任务配置](../configs/training/shared/physical_bottle.yaml)固定37条训练／15条验证轨迹及源episode分配，预期训练23,802行、验证9,309行。统计量仅由训练划分计算。数据源和生成目录由该配置管理，实际导出通过validator核对。

配置中的通用数据窗口为16步；[LeRobot ACT配置](../configs/training/act/lerobot.json)的策略预测跨度为60步，训练加载器据此构造窗口。这两个参数属于不同层级。

命令与训练说明见[复现](RH56_REPRODUCTION.md)和[ACT](../training/act/README.md)。
