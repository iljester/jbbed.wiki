Buttons are the tools for formatting text and normally in an editor they appear at the top, above the editor.
Jbbed has several buttons by default:

`'b', 'i', 'u', 's', 'link', 'img', 'vid', 'ol', 'ul', 'li', 'quote', 'code', 'size', 'font', 'color', 'h', 'alignleft', 'aligncenter', 'alignright', 'hr', 'spoiler', 'smileys', 'jsf', 'clear'`

You can add or remove buttons in several ways. 

Note: `#` is placeholder for separators. So, to create groups of buttons use: 

`'b', 'i', 'u', 's', '#', 'link', 'img', 'vid'`

Remember that to handle buttons in bars, you can use arrays or inline style with the | separator. So:

`['a', 'b', 'c']` or `'a|b|c'`

### Rebuild bars

You can customize the bars, removing the default ones, by simply replacing them with custom ones.

```js
  $('#mytextarea').jbbed({
    bars: {
       1: 'b|i|u' // or ['b', 'i', 'u']
    }
  });
```
In this case, the default bars will be replaced by the customized one. Through this system you can redistribute the buttons according to your style.

### Selective remove buttons

```js
  $('#mytextarea').jbbed({
    selectiveRemove: 'b|i|u' // or ['b', 'i', 'u']
  });
```
This is a surgical way to eliminate unwanted buttons.

### Add new buttons

You can add new buttons to those set by default by simply adding them to existing bars or by creating a new bar.
Bars should be created by adding the sequence number. After 1 and 2, you can add 3, then 4 etc. That is, of course, unless you have deleted the default bars and created new ones.

```js
  $('#mytextarea').jbbed({
     bars: {
        1: 'b|i|u etc...',
        2: 'font|size|color... etc',
        3: 'customButton... etc.'
     },
     keepBars: true
  });
```
Setting keepBars to true will keep the default bars, and you can add the new buttons without removing the default ones.

### Drop-down menu

In some cases simply adding a button to the bar, however necessary, is not enough to make it functional. This is the case with selection menus, which require configuration of the select parameter, where the drop-down menu options are to be entered. The following is an example:

```js
$('#mytextarea').jbbed({
  bars: {
     1: 'b|i|u etc...',
     2: 'size|color'
  },
  keepBars: true,
  select: {
    size: ['10px', '15px', '20px', '25px', '30px' ],
    color: ['Black:#000000', 'Grey:#808080', 'Lightgrey:#d3d3d3', 'Blue:#0000ff', 
    'Lightblue:#add8e6', 'Green:#008000', 'Lightgreen:#90ee90', 'Purple:#800080', 
    'Violet:#ee82ee', 'Pink:#ffc0cb','Brown:#a52a2a','Saddlebrown:#8b4513',
    'Red:#ff0000','Orange:#ffa500','Yellow:#ffff00','White:#ffffff']
  }
});
```

In this example, we have two assumptions. The first is that of font size, where we do not have a "key:value" string, only the value. This happens when it is not necessary to have a key acting as a label and a value, but only a value acting as both. 
If, on the other hand, it is necessary to have a label and a value, simply divide the key and value of each array element by the colon (:).

### Single Tag

Some buttons must render a single tag instead of an open and close tag. Once you have added the button to the bar, in case your button is a single tag, you must also register it in the "single" parameter. This will allow the editor to understand that you do not want a closing tag.

```js
$('#mytextarea').jbbed({
  bars: {
     1: 'b|i|u|img|hr etc...',
  },
  keepBars: true,
  single: 'hr|img' // or ['hr', 'img'],
});
```

Note in the example that line (hr) and image (img) buttons have been added that do not require a closing tag. In order for them not to render, they were included in the "single" parameter.

### Modal buttons

On Jbbed there are also modal buttons. Currently this option can be used for custom buttons that are drop-down menus or input fields. By default, the editor uses the input field for custom buttons. For the button to be a modal with drop-down menus, it must be implemented in the select parameter.
Note: In the default settings, however, there are special modal buttons (smilyes and colors). You can create your own special modal button, too, by overriding the modalDialog method in the Jbbed class.

By default and not modifiable via parameters, some buttons are set as modals (img, link, vid, jsf and smilyes). The others can be managed via the modal parameter and modalArgs.keepDefault. The latter parameter, if set to true allows new modal buttons to be added without removing the default ones.

Example of adding a new modal button to preesisent ones:

```js
$('#mytextarea').jbbed({
  bars: {
     1: 'b|i|u|img|hr etc...',
     2: 'myModalButton'
  },
  keepBars: true,
  modal: ['myModalButton']
});
```

Example of overwriting the default modal buttons with those set by the user:

```js
$('#mytextarea').jbbed({
  bars: {
     1: 'b|i|u|img|hr etc...',
     2: 'myModalButton'
  },
  keepBars: true,
  modal: ['myModalButton'],
  modalArgs: {keepDefault: false}
});
```










    










    