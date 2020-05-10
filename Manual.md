# How to use the addon?
Based on user experience survey, the addon is quite easy to use. Even beginner users found it quite intuitive. But there are a lot of settings and customization features for the charts so it can be demanding or intimidating.

I suggest reading the **[README](https://github.com/Griperis/BlenderDataVis/)** on the master branch before digging deeper into the addon. Accepted formats and basic usage is described there.

## Preferences
![Preferences UI](https://pqfvsw.db.files.1drv.com/y4m-Xt4hToSoCUNBTaQigYdJKbATZphq3dTC8NWDCerPFy6Yj_xljv2HL4FhdZQYRbihxhUS416yPN6Q8nv4OiuAYguYwDaPAS3NxyyVhZHfwYa_jyuJzYZ-vSRZbbbosex9aVFuM14IHFV9cebXiiHLa7hIlpPGRKR2QYSIw7sy2PPxi1tiB2y3onOgFtiYXnV3YrmeDx0QHddP7DtJ5MwTg?width=479&height=259&cropmode=none)

### Python dependencies
To create a **surface chart**, a technique named interpolation is used (to shape your scattered data into grid). It is provided by python module SciPy, which is not available by default in Blender Python. If you do not have dependencies installed already, there is a button which can do it for you. It is a best-effort approach if somebody has Blender compiled by themselves or uses custom python installation, successful installation is not guaranteed. Connection to the internet is needed. Tested on fresh Blender install on Windows 10 / Ubuntu 19.04.

### Panel position
If you hate to have your sidebar clustered with all of the addons, you can move the panel wherever you want. Lookup possible positions (settings respectively named to Python names in the documentation) in [Blender Python documentation](https://docs.blender.org/api/master/bpy.types.Space.html). 

## Load data
![Load Data UI](https://9lcjhg.db.files.1drv.com/y4moiO4a_sQi5Kt4qRMBUVdS-X95cmGoRsgeJumQel8QQcHll4odTu5DDaxbTk12VUIfQRCBc-erulFZsbTdiXs6YopYb026hHSSVgM0xEuFaZP1Cg-rDptYMuZKb3J1yReK8Uqr0kn9-B-sLQdAnH5s9Bxxl7-KadLIDMRxOUa_lQQ4kE2xqtXceby8D-FfKvfVlTwu4edgdyibmdz1yY25A?width=227&height=229&cropmode=none)

Currently, the CSV format is supported. You can create multiple charts with loaded data.
- Press N to display sidebar and select DataVis tab
- Press "Load data" button to invoke modal window of your filesystem and select the desired CSV file
- If loaded successfully results of data analysis should be displayed. Important is the filename, so you are working with the right file, others are for information only.

## Create a chart
With already loaded data you can use the "Add object" menu to choose a chart, that is available for your data. All data points are **normalized into 1m** cube. Different chart parts are parented, so you can manipulate with the chart by its **container** without selecting all the objects.
- Charts that cannot be created from data or if you have not loaded data are greyed out and cannot be created
- Select a chart of your choice, which invokes properties menu

## Properties
Properties are divided into groups. Each provides customization to different chart component. All components are made in a way so you can manipulate with them afterwards even after addon execution. Axis, header, text and chart objects have different materials so you can choose the style. If the chart is available for both categorical and numerical data you can override the default settings, same with 3D or 2D, the decision is left upon you.
Not every setting is available for every chart.
### Chart header
![Header UI](https://zfxmmw.db.files.1drv.com/y4m1RzIFEk8Kpj0qjUXvVyae48lyLSBS98KEKAolnRKFHd5QbUAWHigi5xqNr-G8I97G6ZM0n_o9wH95VLmtTXuEgXnwR2kKxHnxpc9t90u_VxZTPkzWiQdkhR_3b0bGT0CkV0_BHjFaJsBVV_OgllyadOsKmymC9YXvrrHRgQz2iVfJeFr49HKPEDaRfYdL2wW0_Td82ZrI1ULJMvUlOEZIQ?width=307&height=91&cropmode=none)

- **Create** - enable or disable header
- **Size** - the size of the header
- **Value** - the actual text of the header

### Legend
![Legend UI](https://vsc62q.db.files.1drv.com/y4mjPmCs0o-UzpzRG8wqjgpVkYLijdBaXd4lF5V5_GTfMJxrnWCy7o_a8OBFsj2Aj8kxqD--5NPwexHs2cRat47pw9DetQMZEqp4V9E7d0bhSpRI4KGL6KO-1w36NnWQ7i6hzLgMvFaQmjsyyEwDYsqwyjpXPSh7rXvJtYXyCep0TzgWuHRoZcKL7oG4fCjFeqEgn5sHPyv2Fz2iE51ZEgxAQ?width=302&height=86&cropmode=none)

Data for the legend are taken from values and associated colour in the chart. Items in legend align themselves based on size.
- **Create** - enable or disable legend
- **Item size** - the size of the colour mark and text
- **Position** - right or left side of the chart

### Axis
Settings that are relative to displayed data and to axis objects.

![Axis UI](https://jyuxwq.db.files.1drv.com/y4mx9qhV0nfeAMXlWBrp8WsTKuKs40qTETvHGoqb21_zGuL-jUA1KM8YLZjEXYJPeK0U_Lh_zqMDP5-jWUpuzxxtXsOH4RXbuB7Z3k9_B5DUykeZwUubTxOiPKeX1-pAj8KKnhD0v5gi2MrjkvxUDcdbiXugER8upyQ9rW2wtrskL3OQ1gfCsFkITJ14U5jF3AGq9s8vFT3xFR84oMuyh0x2A?width=304&height=216&cropmode=none)


- **Ranges** are calculated from data automatically (Minimum and maximum from each column), but they are overridable. If you want to display multiple data series customizing ranges can help you. 
- **Create axis object** - creates axis lines and tick labels. 
- **Steps** - if the automatic-step setting is selected steps are calculated depending on the range of data `step = range / 10` so 10 steps are generated automatically. You can customize step of each axis if you turn off automatic steps. For categorical data, step size changes how many labels are displayed.
- **Z-axis position** - change the position of the vertical axis so it does not interfere with your data
- **Padding** - space between chart and axis
- **Thickness** - how thick are axis lines
- **Tick mark height** - the height of tick marks

Ticks and label settings are not available without creating axis object.

### Ticks
![Ticks UI](https://kprfyw.db.files.1drv.com/y4mhtdJ7tOTbZSiRQcSHTBXR26TX4ZsFTcrH0yFqSHT-CW3QYm9aDqK9FYxMiFq6lm5W8yToTL9Ye96XjT1vdQoNjwEI5WYmf0EOQ9m5ZThRMWApEqMmwT9eSZ5qieS0OOs3pB6vZ8_1Hgnn6cu-UBCOXbi0UIO9Z12kgRGe0dUzNvwX4L6PmC89l4k7p9MiCFXCVE0amF24ZFTAR7zahCClw?width=307&height=95&cropmode=none)

- **Format** - displayed format of numbers if axis displays numerical values
- **Text size**
- **Decimal places**

### Labels
![Labels UI](https://z8pz1g.db.files.1drv.com/y4mLIAhbezJ24Os_dGlLS-PwKlBKXZvkxA8UV4MXM3H8vrwN0PzVwBygvLXf5qRE20yEG7hqEw6yP7K6CsK3pOwaBOleUh5VEbttNDOk0E8mr2f-yzQkF_k_H-0k3HeGgb6z1Hj4tVvI0VH0kWEdYmYZLoLHOpxA8DicVUnLMpNFVk3LsmaDcxEf0nt1-DZ_1odbqNPqUlxIRlY__1P_bu3yw?width=307&height=91&cropmode=none)

- **Create** - enable or disable labels
- **From data** - if the first line in your CSV is heading you can use those data for axis labels
- **X/Y/Z Label** - if you do not use labels from data, you can enter custom ones

### Colors
![Colors UI](https://xq6hbg.db.files.1drv.com/y4mLzMrbWpRwHJPVYAGiqXCiXqXqoBT4SElBBXhTEoIJLI4t577Ji3-O399e7M45ZXbmGBbAH3iYz1x6xEmRcNem8p9WT0aQ_ijSyxqH3ecgGGqx7Xymu8486wMpLW6hDrBqWlHnYlxQwLEmvydZKWbt-2MsNkZhLN-67Bdz9PHm-yJPEgO8tHSUWkI03mVguV6i3JUNPO9mUa-XlZGmGb4GA?width=305&height=133&cropmode=none)

- **Use nodes** - Use material with shader nodes or default one. If its possible addon automatically creates shader for the chart (so it does not need to create material for each object).
- **Color type** - _Gradient_ - creates colour ramp in the shader that (customizable in shading tab) or different materials for each chart object based on its position. **Z** values are affecting data as default. _Random_ - creates random colours for each data (can make your chart misleading, cause it doesn't handle multiple values of the same colour). _Constant_ - one colour for every chart object.

### Animation
![Animation UI](https://wtziew.db.files.1drv.com/y4mGEraXrDEzLGNA6sbzeyoscJ7lw3cklfgAjJRDaBJnILNMIdtK85dDfEDNVe-btcwrkpCD1Iul2vc2FPtAJNAJaJAi5EK43XCLDNOImS3xGxr84KZ1wcrJLwo8rz-soTbPG-Nwc6wT0ZQSU65dWwqAumdEQisGnOj98Z2iFSAHY1EjIOZJ0dfE0X8TO7obI1y4ovLw-oS3BwamjHTn7iPzQ?width=298&height=84&cropmode=none)

If data has more than 3 dimensions, animation settings show up and it's possible to create keyframes between data timestamps. 
- **Animate** - create animation keyframes
- **Keyframe spacing** - the distance between keyframes in animation

### Specific chart properties
Some charts have settings that are specific. Bar and point chart you can choose the object which is going to be used to represent the data. The surface chart has grid size and interpolation type settings and so on. These settings are explained in Blender.

## I hope you found what you were looking for, please submit an issue or write to me otherwise.



 
