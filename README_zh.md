# ysy-data-analysis-helper (MamPlotly)

一组用于日常数据分析与科研绘图的轻量工具。不是“大而全”的绘图库，而是薄封装，帮你更快画出一致风格的图。

---

## 这是什么

A Personal Data Analysis Utils Group. Tiny, pragmatic helpers for day-to-day data analysis.

保持 `matplotlib/plotly` 的全部灵活性，同时减少样板代码，统一风格，适用于实验记录、报告插图、频域分析与论文制图。

由于首个较完善的实用发布包有个好听的别名 `mamplotly`（**曼波地**，曼波～曼波～），所以你也可以称这个包为 **MamPlotly**。

本项目与安装包目前**正式名称**均为 `ysy-data-analysis-helper`（核心实现带有强烈的 YSY 风格）。

---

## 最小示例

更完整示例见仓库的 `mamplotly_example.ipynb`。

```python
import numpy as np
import mamplotly as mb                    # 推荐：别名“曼波地”
from ysy_data_analysis_helper import iplot, mam_bode_plot, register_all  # Ultra

x = np.linspace(0, 10, 1000)
y = np.sin(x)

# 一行快速成图
mb.mamplot(x, y, 'sin(x)', plot_title='Single', y_label='Amplitude')

# 交互绘图（Notebook 中常设 return_fig=False）
iplot(x, [np.sin(x+i) for i in range(3)], [f'sin({i})' for i in range(3)],
      'Test iplot', legend_title='Functions', return_fig=False)
```

---

## 使用的方法

**安装**

```bash
pip install https://raw.githubusercontent.com/liuyinchu/ysy-data-analysis-helper/main/artifacts/ysy_data_analysis_helper-1.7.0-py3-none-any.whl
```

**导入与兼容**

**注意：请从完整包名导入 Ultra 功能。**

```python
import mamplotly as mb                            # 新推荐接口
from ysy_data_analysis_helper import iplot, mam_bode_plot, register_all

# 兼容原版（保持可用）
import ysy_data_analysis_helper as yph
yph.plot(...); yph.temp_style(...); yph.print_preset_styles()
```

**核心 API（精简）**

* `mb.mamplot(x, y_or_tuple, labels, plot_title='', x_label='', y_label='', plot_type='curve', legend_out=True, svg_save=False, ...)`
* `iplot(x, y_list, label_list, plot_title, legend_title=None, return_fig=False, ...)`（基于 Plotly 的交互绘图）
* `mam_bode_plot(system=None, w=None, mag=None, phase=None, template=None, ...)`（传 `system` 或同时传入 `w/mag/phase`）
* `register_all()`（注册 `sci_plotly`、`sci_notebook` 等模板）
* `mb.print_preset_styles()` / `mb.temp_style([...])`

---

## 其它相关的细节

* **设计理念**：薄封装，快速出图与风格一致；不企图替代 `matplotlib/plotly`，而是与之配合。
* **Ultra 使用建议**

  * **原生 JupyterLab**：直接使用基于 Plotly 的 Ultra 封装（如 `iplot`）。
  * **VSCode**：推荐先设置

    ```python
    import plotly.io as pio
    pio.renderers.default = "browser"
    ```

    这样大幅减少在 VSCode 中的渲染问题与卡顿。
* **依赖**：Python ≥ 3.11；`matplotlib`、`plotly`、`scipy`；静态导出建议安装 `kaleido`。
* **限制**：这不是完整绘图库；当需要复杂自定义时请直接使用原生 `matplotlib/plotly`。
* **许可证**：MIT。

> 想更快、统一地把“能画出来”变成“一行就够、风格一致”，用它。完整示例请看 `mamplotly_example.ipynb`。
