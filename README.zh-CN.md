# Gerber_PCB1_2025-12-30

## 中文说明
这是一个用于 PCB 制造的 Gerber/钻孔/测试数据集合，可直接提交给板厂。

### 主要文件
| 文件 | 用途 |
| --- | --- |
| Gerber_TopLayer.GTL | 顶层铜 |
| Gerber_BottomLayer.GBL | 底层铜 |
| Gerber_TopSilkscreenLayer.GTO | 顶层丝印 |
| Gerber_BottomSilkscreenLayer.GBO | 底层丝印 |
| Gerber_TopSolderMaskLayer.GTS | 顶层阻焊 |
| Gerber_BottomSolderMaskLayer.GBS | 底层阻焊 |
| Gerber_TopPasteMaskLayer.GTP | 顶层钢网 |
| Gerber_BoardOutlineLayer.GKO | 板框/外形 |
| Drill_PTH_Through.DRL | 通孔钻孔 |
| Drill_PTH_Through_Via.DRL | 过孔钻孔 |
| Gerber_DrillDrawingLayer.GDD | 钻孔示意 |
| Gerber_DocumentLayer.GDL | 工艺/文档层 |
| FlyingProbeTesting.json | 飞针测试数据 |

### 示意图
![PCB示意图](pcb_diagram.png)

### 使用建议
1. 将目录内全部文件打包为 ZIP 提交给板厂。
2. 使用 Gerber Viewer 预览并确认层叠、板框和钻孔信息。
3. 如需补充加工参数（板厚、铜厚、阻焊颜色等），请在下单时单独填写。

## License
Mulan PSL v2. See `LICENSE`.
