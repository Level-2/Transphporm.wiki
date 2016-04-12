# @import

Like CSS, Transphporm supports `@import 'filename';` You can store common display logic in one place and include it in another tss file.

For example, you can write a TSS file that re-populates form data from post using:

```css
form textarea {content: data(attr(name))}
form input[type="text"]:attr(value) {content: data(attr(name))}

```

If you store this in `form.tss` you can import it in another tss file using the code:

```css
@import 'form.tss';
```

For information on how this works, see the section on [populating forms](#).