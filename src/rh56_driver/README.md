# RH56 六通道驱动

| 文件 | 职责 |
| --- | --- |
| `hand_schema.py` | 规范／协议顺序、原始值与归一化、开合方向 |
| `serial_backend.py` | USB／RS485报文、寄存器交易与反馈 |
| `pc_direct_control.py` | 实测激活、目标约束、反馈资格与接触停止 |
| `pc_direct_worker.py` | 命令优先工作线程、分频反馈、重复抑制和时序统计 |
| `telemetry.py` | 有界异步遥测记录 |

规范顺序：`index, middle, ring, pinky, thumb_close, thumb_lateral`。打开传输与激活分离，激活从实测状态建立保持目标。

[硬件与参数](../../docs/RH56_ENGINEERING.md#rh56-hand) · [手部重定向](../quest_jaka_sim/) · [调用关系](../../docs/RH56_SOURCE_MAP.md)
