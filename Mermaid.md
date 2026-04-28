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

## classDef edges

<pre>
```mermaid
flowchart LR
    A e1@-->|foo|B
    A e2@-->|bar|B

    class e1 red
    class e2 red

    classDef red color:red,stroke:#ff3
```
</pre>

```mermaid
flowchart LR
    A e1@-->|foo|B
    A e2@-->|bar|B

    class e1 red
    class e2 red

    classDef red color:red,stroke:#ff3
```

[ref](https://mermaid.ai/open-source/syntax/flowchart.html#styling-and-classes)

## make node link
<pre>
```mermaid
flowchart LR
    A -->|foo|B

    click A "https://example.com"
```
</pre>

```mermaid
flowchart LR
    A -->|foo|B

    click A "https://example.com"
```