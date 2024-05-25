Welcome to the jbbed wiki!

Jbbed is a bbcode editor that can be used with jQuery. It is simple to use and for basic use requires a short implementation.

### Basic Usage

```js
$('#mytextarea').jbbed();
```
Or if you want multiple instances in a single page, the advice is to use jbbedMu:

```js
$('.mytextarea').jbbedMu();
```

### Basic output in php

```php
echo jbbed_convert( $string );
```
