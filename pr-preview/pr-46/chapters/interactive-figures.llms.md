# Interactive Figures

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-01 15:01:20 (PST)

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

## 3 Let the reader hide layers and groups

Where a library allows it, give the reader a control that shows or hides each layer of an interactive figure, such as the data points or a fitted curve or surface, and each group, such as one class or one dataset. A layer that covers another can hide what the reader wants to see: a dense cloud of points can hide a fitted surface, and a surface can hide the points behind it. Hiding a group lets the reader compare the remaining groups without clutter. Show every layer and group by default.

In plotly, give each trace a `name` and set `showlegend: true` in the layout: clicking a legend entry hides or shows its trace, and double-clicking one shows that trace alone. Give the traces of one group the same `legendgroup`, so that one click hides the whole group. In Observable Plot, which draws a static image, add an `Inputs.checkbox` for the layers and another for the groups, and draw only the checked ones.

> **NOTE:**
>
> **Example 2 (Checkboxes for the points, the lines, and the groups)** The figure draws two groups of points, each with its least-squares line. The first checkbox shows or hides the points and the lines, and the second shows or hides each group.
>
> Show JavaScript code
>
> ``` js
> viewof tgLayers = Inputs.checkbox(["points", "fitted lines"], {value: ["points", "fitted lines"], label: "layers"})
> ```
>
> Show JavaScript code
>
> ``` js
> viewof tgGroups = Inputs.checkbox(["A", "B"], {value: ["A", "B"], label: "groups"})
> ```
>
> Show JavaScript code
>
> ``` js
> tgPoints = [
>   {g: "A", x: 1, y: 1.2}, {g: "A", x: 2, y: 1.9}, {g: "A", x: 3, y: 3.2},
>   {g: "A", x: 4, y: 3.8}, {g: "A", x: 5, y: 5.1},
>   {g: "B", x: 1, y: 3.1}, {g: "B", x: 2, y: 3.0}, {g: "B", x: 3, y: 3.6},
>   {g: "B", x: 4, y: 3.5}, {g: "B", x: 5, y: 4.2}
> ]
> // The least-squares line of one group, drawn from x = 0.5 to x = 5.5.
> tgLine = (g) => {
>   const pts = tgPoints.filter((p) => p.g === g);
>   const mx = d3.mean(pts, (p) => p.x);
>   const my = d3.mean(pts, (p) => p.y);
>   const slope = d3.sum(pts, (p) => (p.x - mx) * (p.y - my)) / d3.sum(pts, (p) => (p.x - mx) ** 2);
>   return [0.5, 5.5].map((x) => ({g, x, y: my + slope * (x - mx)}));
> }
> tgShown = tgPoints.filter((p) => tgGroups.includes(p.g))
> tgLines = tgGroups.flatMap(tgLine)
> Plot.plot({
>   width: 400, height: 260, grid: true,
>   x: {domain: [0, 6], label: "x"}, y: {domain: [0, 6], label: "y"},
>   color: {domain: ["A", "B"], range: ["#0072B2", "#D55E00"], legend: true},
>   marks: [
>     tgLayers.includes("points") ? Plot.dot(tgShown, {x: "x", y: "y", fill: "g", r: 5}) : null,
>     tgLayers.includes("fitted lines") ? Plot.line(tgLines, {x: "x", y: "y", z: "g", stroke: "g", strokeWidth: 2}) : null
>   ]
> })
> ```
>
> With both groups shown, the steeper line of group A crosses the line of group B. Hiding the points leaves the two lines, and hiding group B leaves group A alone on the same axes.

Back to top
