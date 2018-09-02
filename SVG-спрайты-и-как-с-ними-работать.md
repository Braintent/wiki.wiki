[СИМВОЛЬНЫЙ SVG-СПРАЙТ. ПОДРОБНОЕ РУКОВОДСТВО](http://dreamhelg.ru/2017/02/symbol-svg-sprite-detail-guide/)

[Перевод Styling SVG <use> Content with CSS](https://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/)
[The Best Way to Embed SVG on HTML (2018)](https://vecta.io/blog/best-way-to-embed-svg/)
[How to apply a style to an embedded SVG?](https://stackoverflow.com/a/4906603/3161291)

```js
<object id="svgObject" data="img/svgfile.svg" type="image/svg+xml" height="50" width="50">
Your browser doesn't support SVG
</object>
<svg height="40px" width="40px" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 800">
<rect id="svgItem" width="800" height="800" fill="red"></rect>	<circle cx="400" cy="400" r="400" fill="blue"></circle></svg>
window.onload=function() {	// Get the Object by ID	var a = document.getElementById("svgObject");	// Get the SVG document inside the Object tag	var svgDoc = a.contentDocument;	// Get one of the SVG items by ID;	var svgItem = svgDoc.getElementById("svgItem");	// Set the colour to something else	svgItem.setAttribute("fill", "lime");};
```