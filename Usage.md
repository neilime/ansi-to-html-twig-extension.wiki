## Twig Extension

The Twig extension provides the `ansitohtml` tag and filter support.

Assumed that you are using [composer](http://getcomposer.org) autoloading.

Adds the extension to the Twig environment:

```php
$twig->addExtension(new \Twig\Extension\AnsiToHtmlExtension());
```

## Twig Token Parser

The Twig token parser provides the `ansitohtml` tag :

```php
$twig->addTokenParser(new \Twig\TokenParser\AnsiToHtmlTokenParser());
```