# Requirement

## HTML

The HTML document must include *WeiSen.css* and *WeiSen.js* in the `head` tag.
**Notes**: Remember to replace the path to the relative path.

```html
<!-- WeiSen.css -->
<link rel="stylesheet" href="src/css/WeiSen.css" />

<!-- WeiSen.js -->
<script src="src/js/WeiSen.js"></script>
```

Additionally, the document must have a `div` tag with id `game` given.

```html
<body>
    <div id="game">
    </div>
</body>
```
Check [Example.htm](https://github.com/tejaboy/weisen/blob/master/examples/Example/Example.htm) for full HTML body.

## JavaScript

You can choose to write your visual novel through in-line JavaScript or external. The recommend way is through external.

**Important**: Check out the [Workflow](https://github.com/tejaboy/weisen/wiki/Workflow) to have a better understanding for working with WeiSen.

### External JavaScript

1. Create a new JavaScript file (e.g. VisualNovel.js).
2. Include the JavaScript file in the `head` tag of the HTML page with `async` attribute.
```html
<script src="VisualNovel.js" async></script>
```
3. Write your JavaScript in this file.

### Example JavaScript

```javascript
WeiSen = new _WeiSen();
startGame();

async function startGame()
{
	preload();
	
	WeiSen.set_size("100vh", "100vw");
	WeiSen.set_background("background.png");

	JingSen = new Character("Jing Sen");
	await JingSen.say("A very warm welcome developer!");
	await JingSen.say("Thank you for choosing WenSen.js!.");
}
```

## CSS

The base CSS file should be enough. However, if you wishes to override the CSS file, you can easily do so by either changing the content in `src/css/WeiSen.css` or create your own CSS style sheet.

### Override by external style sheet

To override, make sure that your external style sheet is loaded after WeiSen.css in the `head` tag.

```html
<!-- WeiSen.css -->
<link rel="stylesheet" href="src/css/WeiSen.css" />

<!-- Custom CSS -->
<link rel="stylesheet" href="src/css/custom.css"" />
```