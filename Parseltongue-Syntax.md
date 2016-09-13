The following regex matches a single clog:

```
(#\{\s*(\$\d+|@\d+|'.*'|\d+|-?\d+(.\d+)|true|false)(\s*\|\s*\w+(\(\s*(\$\d+|@\d+|'.*'|\d+|-?\d+(.\d+)|true|false)?(\s*,\s*(\$\d+|@\d+|'.*'|\d+|-?\d+(.\d+)|true|false)\s*)*\s*\))?)*\s*\})
```

It looks complicated, but it's pretty simple: A clog has two basic components wrapped inside `#{ }`:

1. Parameters - One of the following (matches regex `\$\d+|@\d+|'.*'|\d+|-?\d+(.\d+)|true|false`)
  1. A reference to one of the parameters passed to the string formatter. This is a 1-indexed number preceded by a dollarsign - `$1` 
  2. A reference to the result of one of the previous clogs. This is a 1-indexed number preceded by an 'at' symbol - `@1`
  3. A literal string, enclosed in single quotes `'hello world'`
  4. A literal integer - `12`
  5. A literal double - `-0.3`
  6. A literal boolean - `true` or false`
2. Formatters