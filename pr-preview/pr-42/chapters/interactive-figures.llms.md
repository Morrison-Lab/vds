# Interactive Figures

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-11-30 04:46:45 (PST)

## 1 Keep the axes fixed under a slider

A figure with sliders redraws its curve or surface each time the reader moves one. Keep the ranges of its axes fixed by default, so that moving a slider moves the curve or surface relative to the axes. A figure whose axes rescale to fit each redraw can look almost the same at every setting: the curve moves, and the axes move with it.

> **NOTE:**
>
> **Example 1 (A line with fixed and rescaling axes)** The slider sets the slope of a line through the origin, drawn for inputs from 0 to 1. The left panel fixes its vertical axis at `[-5, 5]`, and the right panel lets Observable Plot choose the vertical axis from the line.
>
> Show JavaScript code
>
> ``` js
> viewof fxSlope = Inputs.range([-5, 5], {value: 1, step: 0.1, label: "slope m"})
> ```
>
> Show JavaScript code
>
> ``` js
> fxLine = [{x: 0, y: 0}, {x: 1, y: fxSlope}]
> fxPanel = (title, y) => html`<div><b>${title}</b>${Plot.plot({
>   width: 300, height: 240, grid: true,
>   x: {domain: [0, 1], label: "x"}, y: {...y, label: "y"},
>   marks: [Plot.line(fxLine, {x: "x", y: "y", stroke: "#0072B2", strokeWidth: 3})]
> })}</div>`
> html`<div style="display:flex;flex-wrap:wrap;gap:2em">
>   ${fxPanel("Fixed axes", {domain: [-5, 5]})}
>   ${fxPanel("Rescaling axes", {})}</div>`
> ```
>
> As the slope changes, the line on the left tilts. For any slope but 0, the line on the right runs corner to corner across the panel, and only the tick labels change.

## 2 Choose the fixed ranges

Choose ranges that show the figure’s starting setting clearly, with room for the curve or surface to move. Ranges that cover every slider setting can flatten the starting view, when a few extreme settings reach far beyond it. Then let the plot cut off the extreme settings at the edge of the axes, and say so in a comment in the code.

Fix every axis whose range the sliders can change, and fix the color scale of a surface colored by height, so that one color marks the same height at every setting. In plotly, set `range` and `autorange: false` on each axis, and `cmin` and `cmax` on the surface. In Observable Plot, set the `domain` of each scale.

A figure can offer a control that rescales the axes, but the fixed ranges are the default.

Back to top
