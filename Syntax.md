# General syntax.

## Code blocks

Blocks of code are separated from text with `{%` and `%}` tags.

For example:
```html
This text is outputted into the response.
{%
# This however, is a code block which is executed.
foo = "bar";
%}
```

## Expressions

Expressions can be embedded into text where they are evaluated, converted into strings and outputted into the response.

```html
<p>{{ 1 + 1 }}</p>
```

Would output:
```html
<p>2</p>
```

XML-entities are always escaped in expressions, so `{{ "foo & bar" }}` would output `foo &amp; bar`. If you want to disable this escaping, you can enclose the expression with `{!` and `!}` instead.

## Comments

Three types of comments are supported in code blocks.

```
# Single line comment.

// Another single line comment.

/*
  Comment which can span multiple lines. These multi-line comments can be
  nested.
*/
```

In HTML, everything inside `{# ... #}` is also considered to be an comment and is omitted from the final output.

If file begins with a shebang (`#!`), it is omitted from the output.