Buttons are the tools for formatting text and normally in an editor they appear at the top, above the editor.
Jbbed has several buttons by default:

`'b', 'i', 'u', 's', '#', 'link', 'img', 'vid', 'ol', 'ul', 'li', 'quote', 'code', 'size', 'font', 'color', 'h', '#', 'alignleft', 'aligncenter', 'alignright', '#', 'hr', 'spoiler', '#', 'smileys', 'jsf', 'clear'`

You can add or remove buttons in several ways.

1) Rebuild bars

```js
  $('#mytextarea').jbbed({
    bars: {
       1: 'b|i|u' // or ['b', 'i', 'u']
    }
  });
```
In this case, the default bars will be replaced by the customized one.

2) Selective remove buttons
```js
  $('#mytextarea').jbbed({
    selectiveRemove: 'b|i|u' // or ['b', 'i', 'u']
  });
```




    