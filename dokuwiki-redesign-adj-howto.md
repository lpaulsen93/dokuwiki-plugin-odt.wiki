# How-To-Adjust

This page gives some hints and tips about how to adjust a plugin to the redesign branch. It is work-in-progress.

## Keeping backwards compatibility

To support the current version and the redesign branch/to differ between the versions your plugin can check for the existence of the class **ODTDocument**:

```php
    if (!class_exists('ODTDocument')) {
        // Code for old/current release of the ODT plugin (backwards compatible)
        ...
    } else {
        // Code for future release/redesign branch
        ...
    }
```

## Adding content
The renderers variable **$doc** can not be used to add content to the document any more. So this will change **nothing** in the ODT document:
```php
    $renderer->doc .= 'This text WILL NOT be added to the document!';
```
Instead call **cdata()** to add plain text:
```php
    $renderer->cdata ('This text WILL be added to the document!');
```

## Replacing _odtSpanOpenUseCSSStyle()
The function **_odtSpanOpenUseCSSStyle()** has been replaced by the more general function **_odtSpanOpenUseCSS()**. So code like the code below:
```php
    $renderer->_odtSpanOpenUseCSSStyle ('color:blue;font-weight:bold;');
```
can simply be replaced with this code:
```php
    $renderer->_odtSpanOpenUseCSS (NULL, 'style="color:blue;font-weight:bold;"');
```
