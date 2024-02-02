Jekyll mainly uses markdown files for site generation but you can directly add html code to a markdown file and jekyll will add it to the page.

## Embed google maps

To embed a google map into a jekyll page, simply lookup the location you want to embed in google maps itself then click on share -> embed map.

![](https://extension.umaine.edu/plugged-in/wp-content/uploads/sites/54/2018/09/embed-map.jpg)

The resulting html look something like this:

```
<iframe src="https://www.google.com/maps/embed?pb=!1m14!1m8!1m3!1d5319.120452341746!2d16.3450192!3d48.1958242!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x476d078a4c90b36d%3A0xac24789f2ab8217e!2sSchmalzhofgasse%208%2C%201060%20Wien!5e0!3m2!1sen!2sat!4v1706889629613!5m2!1sen!2sat" width="400" height="300" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
```

Then simply copy the generated html code directly in your markdown file and jekyll will render it.