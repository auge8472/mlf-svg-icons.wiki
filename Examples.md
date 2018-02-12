## Embedding as CSS background images

The examples shows the embedding of one or more icon as background of a link-button. The icon gets embedded on the left side in front of the link text (for left-to-right writing systems).

This is the HTML-code for the examples.

~~~html
<nav>
 <h2>Main navigation</h2>
 <ul>
  <li><a href="/userarea/">user area</a></li>
  <li><a href="/examples/" class="example-link">examples</a></li>
  <li><a href="/edit.php" id="editor">edit page</a></li>
  <li><a href="/registration.php">registration</a></li>
  <!-- further navigation items -->
 </ul>
</nav>
~~~

The general rules for all links are these.

~~~css
/* general rules for all links in the element nav */
nav a {
  padding: 0.2em 0.2em 0.2em 1.6em; /* give the icon enough space on the left */
  background-repeat: no-repeat;
  background-size: 1em 1em;
  background-position: 0.4em center;
  /* further rules, i.e. borders, colours, margins, etc. */
}
~~~

The CSS for one icon per link looks as follows. In the examples the selectors are once a part of the URL and once a class name.

~~~css
/* the href attribute of the link contains the string 'userarea' */
nav a[href~='userarea'] {
  background-image: url("images/users.svg");
}
/* the link is member of the class 'example-link' */
nav a.example-link {
  background-image: url("images/example.svg");
}
~~~

In the next examples two graphics for one icon will be embedded as CSS background image. The first example uses the ID as the selector and stacks two icons without further changes. The selector in the second example is the complete href attribute. The foreground graphic gets scaled down to `0.6em` (60% of it's size). Because of the additional rules we need to add them also to the second graphic. Because of the mix of rules for image-URL, size, position and non repeating, we need to use `background` instead of `background-image`.

~~~css
/* use the ID as selector */
#editor {
  background-image: url("images/pencil.svg"), url("images/file.svg");
}
/* use the content of the href attribute as selector */
nav a[href='/registration.php'] {
  background: url("images/sign-add.svg") 0.7em 0.5em/0.6em 0.6em no-repeat, url("images/user.svg") 0.4em center/1em 1em no-repeat;
}
~~~