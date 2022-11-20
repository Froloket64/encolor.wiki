# Substitution
The color substitution syntax is defined as follows
```
{pattern: color, pattern1: color1}
```
where `pattern` is a regex pattern to search for, `color` is a color as defined below.

`color` can be one of
```
black, red, green, yellow, blue, purple, aqua, gray
```
or a hex value in full (`#112233`) or short (`#123`) form.

The `{}` can be omitted, however recommended with multiple substitutions specified.

## Examples
Very simple Python syntax highlighting (functions, strings, parens and some keywords)
```
{def|return: red, \(|\): gray, \".*\": green, \w+(?=\(.*\)): yellow}
```

Debug message highlighting (written in file format)
```
{
  ERROR|failed: red,
  WARNING: yellow,
  passed: green
}
```