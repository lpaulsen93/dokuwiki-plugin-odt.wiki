This section describes link creation using the basic link functions which are also called from the DokuWiki parser.

### externallink($url, $name = NULL, $returnonly = false)
Call this function to create an external link. **$url** gives the URL to link to. **$name** gives an alternative text to show instead of the link URL itself. Parameter **$returnonly** is for internal use only in case the function is called by the DokuWiki core/parser and should simply be omitted by plugins.

---

### internallink($id, $name = NULL, $returnonly = false)
Call this function to create an internal link. **$id** gives the page id to link to, e.g. 'wiki:syntax'. **$name** gives an alternative text to show instead of the page id itself. Parameter **$returnonly** is for internal use only in case the function is called by the DokuWiki core/parser and should simply be omitted by plugins.

**Note:**
Internallinks are converted to cross-references to pages inside the ODT document if the page to which is linked to is included in the exported document.

---

### camelcaselink($link, $returnonly = false)
Inserts a camel case link. This is the same as calling **internallink($link, $link)**.

---

### windowssharelink($url, $name = NULL, $returnonly = false)
Call this function to insert an windows share link. **$url** gives the URL to link to. **$name** gives an alternative text to show instead of the link URL itself. Parameter **$returnonly** is for internal use only in case the function is called by the DokuWiki core/parser and should simply be omitted by plugins. **Windows share links are actually rendered as plain text.**

---

### emaillink($address, $name = NULL, $returnonly = false)
Call this function to insert an e-mail link. **$address** gives the mail address to link to. **$name** gives an alternative text to show instead of the link URL itself. Parameter **$returnonly** is for internal use only in case the function is called by the DokuWiki core/parser and should simply be omitted by plugins.

## Code examples for link functions
### Simple external link

The following code:
```php
    $renderer->externallink('https://www.dokuwiki.org/dokuwiki#');
```
generates an external link to the DokuWiki website.

### Simple external link with text

The following code:
```php
    $renderer->externallink('https://www.dokuwiki.org/dokuwiki#', 'DokuWiki');
```
generates an external link to the DokuWiki website. Instead of the link URL the text "DokuWiki" will be displayed. On hovering the mouse over the text, the lnik URL will be displayed in a tool tip.
