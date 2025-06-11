## Show version

<pre>
```mermaid
info
``` 
</pre>

```mermaid
info
```

## merge arrows
<pre>
```mermaid
flowchart LR
    A---B_( ):::empty
    B_-->|3|B
    C---B_

    classDef empty width:0px,height:0px;
```
</pre>

```mermaid
flowchart LR
    A---B_( ):::empty
    B_-->|3|B
    C---B_

    classDef empty width:0px,height:0px;
```

## Math
[mermaid support Katex](https://mermaid.js.org/config/math.html) but as long as below does not render, GitHub does not.

<pre>
```mermaid
flowchart LR
    A["$$f_i$$"]
```
</pre>

```mermaid
flowchart LR
    A["$$f_i$$"]
```