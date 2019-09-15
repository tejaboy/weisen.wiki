WeiSen make use of the awesome JavaScript `async`, `await` and `Promise` methods. Hence, there are some important workflow that you have to follow when working with WeiSen.js.

# Non Singleton Class

As of writing, WeiSen (to be exact `_WeiSen()` is not a singleton class yet. Hence, to get things started, you always have to declare a global variable, `WeiSen` that is an object of the `_WeiSen()` class.

*To be simple (if you do not understand), always start your code with the below format.*

```javascript
WeiSen = new _WeiSen();
```

*I'm working on changing the codebase so that WeiSen would be a declared singleton class*.

# Functions

In order to be able to use most of `_WeiSen()` methods, you will have to declare an async function.  
That's because some methods will return a `Promise` which can only be handled by functions that are declared as `async`.

**Example**
```javascript
async function startGame()
{
    // your code here.
}
```

# Calling WeiSen Methods

To call some of the WeiSen method, you're required to write `await` keyword in front.
It is because those method will return a `Promise` statement which need to be handled before the next line of code can be executed.

**Example**
```javascript
async function startGame()
{
    WeiSen.say("Bernovel", "Hello mate!");
    WeiSen.say("Joel", "Hey friend!");
}
```

In the above example, the textbox will first display "Hello World". Once the user has clicked (or pressed enter or spacebar key), the next line of code will be executed.

**Notes**: Any statement (`if`, `alert()`, `console.log` etc) after `await` will not be executed until this `Promise` is resolved - will handled by WeiSen.js, no worries.

# Why WeiSen use Promise then?

WeiSen.js choose to use Promise because we want to provide developer with a cleaner code base. Without promise, there would be things such as [Callback Hell](http://callbackhell.com/).

With this workflow, your script will have a cleaner codebase for easier debugging and collaboration!
