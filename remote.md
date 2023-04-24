Usage: `multideb remote [bundle in official repository OR link to bundle]`

1. remote does a curl command to check if it's a link to a bundle.
2. if it is, it just downloads it using `wget` and does [local](https://github.com/z-izz/multideb/wiki/local) to it.
3. if it's not a link, then it `wget`s it from the [official bundle repository](https://github.com/z-izz/mdebs).

A working example would be `multideb remote template` or `multideb remote https://example.com/template.tar.gz`