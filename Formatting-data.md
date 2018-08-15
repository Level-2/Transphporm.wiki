Transphporm supports formatting of data as its output. The general syntax for formatting is this:

```css
h1 {content: "content of element"; format: [NAME-OF-FORMAT] [OPTIONAL ARGUMENT OF FORMAT];}
```

### Supported formats
- [String](#string-formats)
- [Number](#number-formats)
- [Currency](#currency-formats)

## String formats

Transphporm  currently supports the following formats for strings:

- uppercase
- lowercase
- titlecase
- nl2br
- html

Examples:


### String format: uppercase

```php
$xml = '
<h1> </h1>
';

$tss = 'h1 {content: "TeSt"; format: uppercase}';

$template = new \Transphporm\Builder($xml, $tss);

echo $template->output()->body;
```

Prints:


```html
<h1>TEST</h1>

```



### String format: lowercase

```php
$xml = '
<h1> </h1>
';

$tss = 'h1 {content: "TeSt"; format: lowercase}';

$template = new \Transphporm\Builder($xml, $tss);

echo $template->output()->body;
```

Prints:


```html
<h1>test</h1>

```



### String format: titlecase

```php
$xml = '
<h1> </h1>
';

$tss = 'h1 {content: "test"; format: titlecase}';

$template = new \Transphporm\Builder($xml, $tss);

echo $template->output()->body;
```

Prints:


```html
<h1>Test</h1>

```

### String format: nl2br
```php
$xml = '
<p></p>
';

$tss = 'p {content: "test1\ntest2"; format: nl2br}';

$template = new \Transphporm\Builder($xml, $tss);

echo $template->output()->body;
```

Prints:

```html
<p>test1<br/>test2</p>

```

### String format:  html

Whenever you use a `content` string, the content is escaped by replacing HTML entities unless you set `format: html`.

```php
$xml = '<p></p>';

$tss = 'p {content: "<h1>My Title</h1>"; format: html}';

$template = new \Transphporm\Builder($xml, $tss);

echo $template->output()->body;
```

Prints:


```html
<p><h1>test1</h1></p>

```



## Number formats

Transphporm supports formatting numbers to a number of decimal places using the `decimal` format. You can specify the number of decimal places:


### Number format: decimal


```php
$xml = '
<h1> </h1>
';

$tss = 'h1 {content: "11.234567"; format: decimal 2}';

$template = new \Transphporm\Builder($xml, $tss);

echo $template->output()->body;
```

Prints:


```html
<h1>1.23</h1>

```

## Currency formats

Transphporm supports formatting currency to a locale-specific number of decimal places, digit separators and a currency symbol in the locale position.

```php
$xml = '
<h1> </h1>
';

$tss = 'h1 {content: "11.234567"; format: currency}';

$template = new \Transphporm\Builder($xml, $tss);

$template->setLocale('enUS');
echo $template->output()->body . PHP_EOL;

$template->setLocale('enGB');
echo $template->output()->body . PHP_EOL;

$template->setLocale('frFR');
echo $template->output()->body . PHP_EOL;

$template->setLocale('deDE');
echo $template->output()->body . PHP_EOL;
```

Prints:


```html
<h1>$1,234.57</h1>
<h1>£1,234.57</h1>
<h1>1 234,57€</h1>
<h1>1,234.57€</h1>
```