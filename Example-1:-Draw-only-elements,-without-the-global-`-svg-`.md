### main way to do it

For several elements, you can use the normal usage and replace the `draw()` method by the `innerdraw()`

```lua
mon_dessin = svg:create()
mon_dessin:addRect()
mon_dessin:addCircle()
mon_dessin:innerdraw()
```

result for `print(mon_dessin:innerdraw())` :

```html
<rect stroke="#000000" fill="transparent" y="10" x="10" transform="" width="10" height="10" ry="0" rx="0" stroke-width="1" />
<circle stroke-width="1" r="25" cy="30" cx="30" transform="" fill="transparent" stroke="#000000" />
```
### Other Way to do it 

All svg elements are composed with these properties:

- name : the type of element (rect, text, polyline, ...)
- content : if the elements have a content (eg: the text content for `<text></text>`)
- strElement : the complete element, with all the parmaters, rendered as a svg string
- all other option : all the element options that are present in svg (eg: x, y, height, width, ...)

you can use the strElement option to get the svg formated string and use it as you want.

```lua
mon_dessin = svg:create()
rectangle = mon_dessin:Rect()
```

result for `print(rectangle.strElement)` :

```html
<rect stroke="#000000" fill="transparent" y="10" x="10" transform="" width="10" height="10" ry="0" rx="0" stroke-width="1" />
```