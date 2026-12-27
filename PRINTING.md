[五件选集](README.md) · [更多汕头建筑与器物](https://swatow.ai/models/)

# 首次打印

这是适配 Bambu Lab P1S 的单色模型集。每个 3MF 使用毫米，包含实体和底座。请自行选择耗材和实际机器参数，文件中没有开机即印的 G-code。

1. 在 Bambu Studio 里选实际的 P1S、喷嘴、热床板和耗材，再把一件 3MF 作为几何模型导入。用 100% 的导入尺寸，勿按标注的比例二次缩小。
2. 保持底座水平，居中贴底。查看机头禁区、裙边和支撑是否越界。清洁热床，确认附着可靠。
3. 可从 0.4 mm 喷嘴、0.20 mm 层高、2 圈墙、10% 填充开始。检查悬垂，按需要调整支撑和间隙。小比例格栅、船索和檐角容易断裂。
4. 在切片预览里看底部三层。swatow.ai 为凹字，接下来一层要跨过字槽。保持底面向下，取件后绕水平轴翻过来即可读。勿向刻字槽内填充支撑。
5. 待底板冷却后取件。先剪断细支撑，分段剥离。从底座受力，避免抓住桅杆、亭檐或壶柄抬起。

| 编号 | 打印与拆支撑 |
| --- | --- |
| C00 | 全景底板较大，预防翘边。检查巷道在预览中是否连成一片。 |
| W01 | 桅杆和帆索周围分段剪除。先释放帆边，不要整体拉拔。 |
| JZ092 | 分别检查三重檐下和柱间支撑，保留翘角。 |
| JZ081 | 预览弧形骑楼和二楼出挑部位，留出拆支撑的侧向通道。 |
| W21 | 先护住壶柄、壶嘴和茶夹。仅供陈列，不能用于食品、热水或明火。 |

参考层数与 PLA 用量来自原型的 PrusaSlicer 2.9.2 数字试切，含原型支撑。公开版另验过底部刻字的几何和首六层切片。估算的用料会随支撑、层高和设备配置变化。尚未进行实机测试。模型为陈列品，留意锐边和细小零件，远离幼儿。

# Printing guide

Import one 3MF at a time as geometry in Bambu Studio. The files contain millimetre-scale meshes with fixed plinths and no machine instructions.

1. Select the actual printer, nozzle, plate and filament. Use the imported dimensions at 100%. Do not apply the historical scale a second time.
2. Keep the engraved side down and centre the base. Check the exclusion area, skirt and supports against the bed limits. Start with a clean build plate.
3. A 0.4 mm nozzle, 0.20 mm layers, two walls and 10% infill are reference settings. Inspect overhangs in the preview. Adjust support interface and clearances for your machine.
4. The first three 0.20 mm layers leave space for swatow.ai. Inspect the bridge above the letters. Avoid support inside the lettering. Turn the finished model over about its horizontal axis to read the mark.
5. Let the print cool. Grip the base, cut supports into small sections and free delicate details gently. See the README in each model folder for specific advice.

The masses and layer counts are estimates from full slices of the source models in PrusaSlicer 2.9.2 with supports. The engraved editions also underwent a geometry and six-layer base check. Physical test prints are still required. These objects are for display. Keep parts away from small children, food, hot water and open flames.

[MIT License](LICENSE) · [swatow.ai](https://swatow.ai/)
