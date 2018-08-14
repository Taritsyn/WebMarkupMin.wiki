If you have fragments of markup, that you would like to preserve, then wrap them in a ignoring comment tags:

```html
<!--wmm:ignore-->
<div class="mermaid">graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
</div>
<!--/wmm:ignore-->
```