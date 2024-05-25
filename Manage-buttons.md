Buttons are the tools for formatting text and normally in an editor they appear at the top, above the editor.
Jbbed has several buttons by default:

`'b', 'i', 'u', 's', 'link', 'img', 'vid', 'ol', 'ul', 'li', 'quote', 'code', 'size', 'font', 'color', 'h', 'alignleft', 'aligncenter', 'alignright', 'hr', 'spoiler', 'smileys', 'jsf', 'clear'`

You can add or remove buttons in several ways. 

Note: `#` is placeholder for separators. So, to create groups of buttons use: 

`'b', 'i', 'u', 's', '#', 'link', 'img', 'vid'`

### Rebuild bars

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

### To remember
To activate or deactivate a button, you will always have to add or delete it from the bars. Regardless of what you do in the other configuration areas.




    