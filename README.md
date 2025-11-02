# ysy-data-analysis-helper (MamPlotly)

A lightweight toolkit for day-to-day data analysis and scientific plotting. Not a “full” plotting library—just thin utilities to make consistent figures faster.

---

## What it is

A Personal Data Analysis Utils Group. Tiny, pragmatic helpers for day-to-day data analysis.

Keeps full flexibility of `matplotlib/plotly` while reducing boilerplate and unifying styles, suitable for lab notes, report figures, frequency-domain analysis, and paper-ready plots.

Because the first practical release ships under the memorable alias **`mamplotly`** (MamPlotly), you may call this package **MamPlotly**.
The project name and installable package name are **`ysy-data-analysis-helper`**.

---

## Minimal example

See `mamplotly_example.ipynb` for complete examples.

```python
import numpy as np
import mamplotly as mb                    # Recommended alias: MamPlotly
from ysy_data_analysis_helper import iplot, mam_bode_plot, register_all  # Ultra

x = np.linspace(0, 10, 1000)
y = np.sin(x)

# One-line quick plot
mb.mamplot(x, y, 'sin(x)', plot_title='Single', y_label='Amplitude')

# Interactive plotting (in notebooks usually set return_fig=False)
iplot(x, [np.sin(x+i) for i in range(3)], [f'sin({i})' for i in range(3)],
      'Test iplot', legend_title='Functions', return_fig=False)
```

---

## How to use

### Install

```bash
pip install https://raw.githubusercontent.com/liuyinchu/ysy-data-analysis-helper/main/artifacts/ysy_data_analysis_helper-1.7.0-py3-none-any.whl
```

### Import & compatibility

**Note:** import Ultra features from the full package name.

```python
import mamplotly as mb                            # New recommended interface
from ysy_data_analysis_helper import iplot, mam_bode_plot, register_all

# Backward-compatible (still works)
import ysy_data_analysis_helper as yph
yph.plot(...); yph.temp_style(...); yph.print_preset_styles()
```

### Core API (concise)

* `mb.mamplot(x, y_or_tuple, labels, plot_title='', x_label='', y_label='', plot_type='curve', legend_out=True, svg_save=False, ...)`
* `iplot(x, y_list, label_list, plot_title, legend_title=None, return_fig=False, ...)`  — Plotly-based interactive plotting
* `mam_bode_plot(system=None, w=None, mag=None, phase=None, template=None, ...)`
  Pass `system` **or** pass all of `w/mag/phase`
* `register_all()` — register `sci_plotly`, `sci_notebook`, etc.
* `mb.print_preset_styles()` / `mb.temp_style([...])`

---

## Other details

* **Design philosophy**: thin wrappers for speed and consistent style; use together with native `matplotlib/plotly`, not as a replacement.
* **Ultra usage tips**

  * **JupyterLab (native)**: use Plotly-based Ultra functions (e.g., `iplot`) directly.
  * **VS Code**: set the renderer first:

    ```python
    import plotly.io as pio
    pio.renderers.default = "browser"
    ```

    This avoids common rendering lag/issues in VS Code.
* **Dependencies**: Python ≥ 3.11; `matplotlib`, `plotly`, `scipy`; for static export, install `kaleido`.
* **Limitations**: not a full plotting framework; for complex customization, use native libraries.
* **License**: MIT.

Use it when you want to turn “I can plot” into “one line, consistent style.” For full usage, read `mamplotly_example.ipynb`.
