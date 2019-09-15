### _WeiSen()
Category: Built-in Class
Brief Description: Singleton Class for WeiSen Engine. Use WeiSen() to access from outside of class.

* **set_size(string height, string width)**  
_Set the size of the game window to the specified height and width._

* **preload_image(string tag, string url)**    
_Preload the image URL and give it a tag name._

* **set_background(string url, string size = “auto”)**    
_Set the background of the game window to the specified URL or resource tag._

* **say(string name, string msg)**  
_Display a textbox in the following format: {name} say: {msg}_

* **show(string name, string sprite, string css)**  
_Display an image as the tagged name. With an optional CSS properties._

* **hide(string name)**  
_Hide the tagged (name) image._

* **prompt(string msg, string default_value)**  
Display a writable textbox with an optional default value. Returns the reply text.

* **ask_choose(array[] options, string msg = "", string name = "")**  
_Display a list of options for user to selected. Returns the clicked options._
