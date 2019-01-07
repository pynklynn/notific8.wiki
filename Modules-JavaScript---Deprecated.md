**Deprecated**

**_Modules are no longer supported from version 5 onward. The library can easily be modified for customizations as needed._**

Version 3.2 added the ability to write modules for the enhancement of the plugin depending on the developers needs. A developer now has the ability to write modules that can be registered to execute before or after the notification content.

Along with the module system in version 3.2, the icon functionality was moved into a module. This includes all CoffeeScript, Scss, and font files used for generating the icon functionality.

## Creating a module

The icon module can be used as reference for creating a module in addition to this documentation.

### Registering a module

notific8 has a function called `registerModules` which takes the following properties:

- `name` {String} - the name of the module
- `renderPosition` {String} - where the module should be rendered, available values are beforeContent and afterContent
- `defaultOptions` {Object} - object containing the default options that this module provides to extend the plugin's list of options; if there are no options, pass in an empty object
- `callbackMethod` {Function} - function that returns the classes to append to the notification and HTML that is to be added to the notification

```coffee
# coffeescript code snippet for registering module
callbackMethod = (data)->
  classes: [ 'example-module-class' ]
  html: '<div>Hello!</div>'
notific8(
  'registerModule'
  'exampleModule'
  'beforeContent'
  { myDefaultOption: true }
  callbackMethod
)
```
```js
// javascript code snippet for registering module
function callbackMethod(data) {
  return {
    classes: [ 'example-module-class' ],
    html: '<div>Hello!</div>'
  };
}
notific8(
  'registerModule',
  'exampleModule',
  'beforeContent',
  { myDefaultOption: true },
  callbackMethod
)
```

### Callback method

The callback method must return an object containing two properties:

- `classes` {Array} - an array of strings representing the classes to add to the notification container
- `html` {String} - the HTML that has been rendered by the module for insertion in the notification at the defined position

As is seen in the icon module, it is generally preferable to use separate functions to render both the class list and HTML. Each of those methods may in turn call other methods, but the practice for naming parent methods for generating classes and HTML is `buildClasses()` and `buildHtml()`, respectively.

The callback method also takes one property called `data` which contains all of the data information for the module up to that point of education including the configuration options passed in for the module. It is generally useful to cache a pointer to this data inside of the module rather than continually passing it through each method. The suggested variable name is `notific8Data`.

```coffee
# coffeescript example
notific8Data = {}
buildClasses() ->
buildHtml() ->
moduleCallback = (data) ->
  notific8Data = data

  classes: buildClasses()
  html: buildHtml()
```
```javascript
// javascript example
var notific8Data = {};
function buildClasses() {}
function buildHtml() {}
function moduleCallback(data) {
  notific8Data = data;

  return {
    classes: buildClasses(),
    html: buildHtml()
  };
}
```

### Containing the code and registering the module

The code for a module should be contained inside of a self-executing function. The function should be sure to include all of the objects from the outside that are used inside of the self-executing function such as `document` and `window`.

### Full module example

```coffee
# coffeescript full example
do ->
  notific8Data = {}

  buildClasses() ->
    [ 'example-module-class' ]

  buildHtml() ->
    '<div>Hello!</div>'

  callbackMethod = (data)->
    notific8Data = data

    classes: buildClasses()
    html: buildHtml()

  notific8(
    'registerModule'
    'exampleModule'
    'beforeContent'
    { myDefaultOption: true }
    callbackMethod
  )
```
```js
// javascript full example
(function() {
  var notific8Data = {};

  function buildClasses() {
    return [ 'example-module-class' ];
  }

  function buildHtml() {
    return '<div>Hello!</div>';
  }

  function callbackMethod(data) {
    notific8Data = data;

    return {
      classes: buildClasses(),
      html: buildHtml()
    };
  }

  notific8(
    'registerModule',
    'exampleModule',
    'beforeContent',
    { myDefaultOption: true },
    callbackMethod
  );
})();
```