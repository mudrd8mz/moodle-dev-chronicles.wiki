> "Web programming is the science of coming up with increasingly complicated ways of concatenating strings." -- [Greg Brockman](https://twitter.com/gdb/status/148293778019581952)

## Essentials

At the lowest code level, Moodle uses [`echo`](http://php.net/manual/en/function.echo.php) to output a text string. Today it is a common syntax to use this language construct as if it was a function - with parentheses -   and with a single parameter.

    echo('<h1>It works!</h1>');

We do not use `print` in Moodle.

Not every content can be sent directly to the browser via `echo()`, mostly for security reasons. Moodle core libraries provide some output formatting helpers. Rough guideline for when to use which helper follows.