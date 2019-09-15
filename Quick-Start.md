# Installation

1. Create a new Project folder in your Desktop.
2. Clone/Download the repo from Github.
3. Move `/src` folder into the project folder.
4. Add the HTML elements.

```html
<!DOCTYPE HTML>
<html>
	<head>
		<title>WeiSen Visual Novel Engine</title>
		
		<meta content="text/html;charset=utf-8" http-equiv="Content-Type">
		<meta content="utf-8" http-equiv="encoding">
		
		<!-- WeiSen.css -->
		<link rel="stylesheet" href="../../src/css/WeiSen.css" />
		
		<!-- jQuery -->
		<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
		
		<!-- Typed.js -->
		<script src="https://cdn.jsdelivr.net/npm/typed.js@2.0.9"></script>
		
		<!-- WeiSen.js -->
		<script src="../../src/js/WeiSen.js"></script>
		
		<!-- Storyline -->
		<script src="VisualNovel.js" async></script>
	</head>
	
	<body>
		<div id="game">
			<div id="choices">
			</div>
			
			<div id="say_name">
			</div>
			
			<div id="say_msg">
			</div>
		</div>
	</body>
</html>
```
Remember to replace line 10 and 19 to the respective CSS and JavaScript file (located in the copied `/src` folder).

5. Save the file as *index.htm* (or whatever you prefer).
6. Create a new file and save it as *VisualNovel.js* in the same folder as the HTML file.
7. Open up *VisualNovel.js* and start coding.

Hint: For methods and property, check the examples' VisualNovel.js.