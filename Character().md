**Character(name)**  
Category: Built-in Class  
Description: Character class for game characters.  

**Example**
```javascript
var Narrator = new Character("Narrator");
``` 

* **say(string msg)**  
_Display a textbox containing the character’s name and msg._

```javascript
await Narrator.say("Hello world!");
```

* **show(string url, string css)**  
_Display an image with the character’s name as tag and optional CSS properties._

```javascript
// Load and display an image.
Narrator.show("Narrator/Happy.png")

// Display a preloaded image at bottom left corner.
Narrator.show("NarratorSmile", {"bottom": 0, "left": 0});
```

* **hide()**  
_Hide displayed images with character’s name as tag._

```javascript
Narrator.hide()
```

* **ask_choose(array options, string msg = "")**  
_Display a list of options for user to selected. Returns the clicked options._

```javascript
var mood = await Narrator.ask_choose(["Happy", "Angry"], "How are you feeling today?"
```
