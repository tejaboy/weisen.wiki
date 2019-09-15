### _WeiSen()  
Category: Built-in Class  
Brief Description: Singleton Class for WeiSen Engine. Use WeiSen() to access from outside of class.

* **set_size(string height, string width)**  
_Set the size of the game window to the specified height and width._

```javascript
WeiSen.set_size("100vw", "100vh");
```

* **preload_image(string tag, string url)**    
_Preload the image URL and give it a tag name._

```javascript
WeiSen.preload_image("EmilySmile", "Emily/Smile.png");
```

* **set_background(string url, string size = “auto”)**    
_Set the background of the game window to the specified URL or resource tag._

```javascript
WeiSen.set_background("bg/background_1.png");
```

* **say(string name, string msg)**  
_Display a textbox in the following format: {name} say: {msg}_

```javascript
await WeiSen.say("Emily", "How are you 😄 ?");
```

* **show(string name, string sprite, string css)**  
_Display an image as the tagged name. With an optional CSS properties._

```javascript
// Load and show an image:
WeiSen.show("Emily", "Emily/Normal.png");

// Show a preloaded image:
WeiSen.show("Emily", "EmilySmile");

// Show image with custom css property - align and bottom right corner.
WeiSen.show("Emily", "EmilySmile", {"bottom": 0, "right": 0});
```

* **hide(string name)**  
_Hide the tagged (name) image._

```javascript
WeiSen.hide("Emily");
```

* **prompt(string msg, string default_value)**  
Display a writable textbox with an optional default value. Returns the reply text.

```javascript
var MC = await WeiSen.prompt("Enter your name: ");
```

* **ask_choose(array[] options, string msg = "", string name = "")**  
_Display a list of options for user to selected. Returns the clicked options._

```javascript
var favorite_color = await WeiSen.ask_choose(["Red", "Pink", "Green", "Yellow", "Blue"], "What is your favorite color?", "Emily");
```
