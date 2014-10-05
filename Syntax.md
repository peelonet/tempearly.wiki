# General syntax.

## Code blocks

Blocks of code are separated from text with `<%` and `%>` tags.

For example:
```html
This text is outputted into the response.
<%
# This however, is a code block which is executed.
foo = "bar";
%>
```

## Expressions

Expressions can be embedded into text where they are evaluated, converted into strings and outputted into the response.

```html
<p>${1 + 1}</p>
```

Would output:
```html
<p>2</p>
```

If expression is written in form `$!expression!`, XML-entities are escaped from the resulting string.

```html
<p>$!"foo & bar"!</p>
```

Would output:
```html
<p>foo &amp; bar</p>
```