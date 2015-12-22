# Loops

Transphporm supports iterating over arrays and data sets using the `repeat` property. You can read each value using the `iteration()` function in the same way you can use the `data()` function.  

For example, consider the following data structure that stores a list of films and their directors:

```php
$data = [
    'films' => [
         [
            'name' => 'Pulp Fiction',
            'director' => 'Quentin Tarantino'
         ],
         [
             'name' => 'Jaws',
             'director' => 'Steven Spielberg'
         ],
         [
            'name' => 'Titanic',
            'director' => 'James Cameron'
         ]
    ]
];
```

Transphporm can iterate over the list using the following code:


```css
ul li {repeat: data(films); content: iteration(name); }
```

Which given the following HTML:

```xml
<ul>
    <li>A list item</li>
</ul>
```

Will generate:

```xml
<ul>
    <li>Pulp Fiction</li>
    <li>Jaws</li>
    <li>Titanic</li>
</ul>
```

Note the use of the `iteration()` function to read the element for the current iteration. The targetted node (`li`) is repeated for each element in the films array thanks to the `repeat: data(films)` property. It's then possible to reference each iterated value using the `iteration` function, which like the `data` function takes an argument for the property to read.

## Repeating complex nodes

In the example above, the element being repeated contains a single text node. However, it's possible to repeat any node even if it contains child nodes. For example:

```xml
<ul>
    <li>
        <h3>Title</h3>
        <p>Director</p>
    </li>
</ul>
```

Using the following TSS:

```css
ul li {repeat: data(films); }
```

Will repeat the node for each film:


```xml
<ul>
    <li>
        <h3>Title</h3>
        <p>Director</p>
    </li>
    <li>
        <h3>Title</h3>
        <p>Director</p>
    </li>
    <li>
        <h3>Title</h3>
        <p>Director</p>
    </li>
</ul>
```

However, this has just repeated each node. Here, we also want to write data into each child node. That's possible using the following TSS:

```css
ul li {repeat: data(films); }
ul li h3 {content: iteration(name); }
ul li p {content: iteration(director); }
```

Which will generate the HTML

```xml
<ul>
    <li>
        <h3>Pulp Fiction</h3>
        <p>Quentin Tarantino</p>
    </li>
    <li>
        <h3>Jaws</h3>
        <p>Steven Spielberg</p>
    </li>
    <li>
        <h3>Titanic</h3>
        <p>James Cameron</p>
    </li>
</ul>
```

This is because the `iteration()` function is available on any child node of the element which has a `repeat` property set.


