# 8x8 像素对称 Logo 组件
## 效果预览
![Logo](https://raw.githubusercontent.com/cognoaI-lab/CognoAI-Whitepaper/main/logo.png)

## 组件定位
Cogno AI 项目核心视觉标识组件，纯代码实现 8x8 像素对称 Logo，无外部资源依赖，可独立预览与工程内集成。

## 文件路径
- 项目根目录：`cogno_ai_bittbrain_v10/`
- 组件完整路径：`cogno_ai_bittbrain_v10/ui/widgets/logo_widget.py`
- 导入路径：`ui.widgets.logo_widget`

## 组件代码
```python
from PyQt6.QtWidgets import QWidget
from PyQt6.QtGui import QPainter, QColor
from PyQt6.QtCore import Qt

base=[(6,3),(5,3),(4,3),(3,4),(4,2),(5,2),(3,3),(2,4)]
full=[p for x,y in base for p in [(x,y),(x,9-y)]]
PAL={(255,0,0):full[:2],(0,255,0):full[2:8],(0,0,255):full[8:]}

class Logo(QWidget):
    def __init__(self):super().__init__();self.resize(320,320)
    def paintEvent(self,_):
        p=QPainter(self)
        p.fillRect(self.rect(),Qt.GlobalColor.black)
        p.setPen(Qt.PenStyle.NoPen)
        c=self.width()//8
        for color,points in PAL.items():
            p.setBrush(QColor(*color))
            for x,y in points:p.drawRect((x-1)*c,(8-y)*c,c-1,c-1)
```

## 终端独立预览
在项目根目录执行：
```bash
python3 -c "import sys; sys.path.append('./ui/widgets'); from PyQt6.QtWidgets import QApplication; from logo_widget import Logo; app=QApplication(sys.argv); w=Logo(); w.show(); sys.exit(app.exec())"
```

## 工程内集成方式
```python
from ui.widgets.logo_widget import Logo

# 嵌入布局示例
logo = Logo()
layout.addWidget(logo)
```

## 设计与工程实现说明
- 视觉结构：上下垂直严格对称，基于 8x8 像素网格绘制，黑色背景，三原色区块展示。
- 色彩语义：红色对应突触，绿色对应树突/轴突，蓝色对应技术护城河。
- 代码精简：最小化导入，无冗余函数与变量，单行初始化方法，无多余格式与空行。
- 绘制逻辑：通过基础点 + 垂直镜像生成完整点阵，按索引分段映射色彩，无重复绘制逻辑。
- 运行特性：无外部图片依赖，纯代码渲染，可任意缩放且保持像素对齐。

## 依赖环境
- Python 3.10+
- PyQt6