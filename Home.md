I.js is a simple library designed to make it as easy as possible to connect a data stream to a template. In the process, we've discovered that it's also not a bad way to bind DOM elements to each other. This was good.

### Instantiation

I.js may be instantiated with the following options: 

```JavaScript
    var tmpl = 'This is the first value: {{first}}. Second has two nested values: {{second.one}} and  {{second.two}}'

    var instance = i({
        id: '<id>',                                      // Required. 
        template: tmpl,                                  // Required. 
        source: (Function || String || Object),          // Required. 
        capture: '#<css-id>',                            // Optional. Required when 'source' is a string.
        hooks: {                                         // Optional. 
            first: Function,
            second: {
                one: Function,
                two: Function
            }
        }
    })
```

##### `id`

The unique id of this instance. Must be unique and must match the element's i-* attribute.

##### `template`

The corresponding template. Must reference at least one variable within double curly-braces.

##### `source`

`source` accepts three different types - Function, String, and Object.

###### Function

A function passed in as `source` is responsible for emitting the data that will be sent. This is so that you may emit your own data stream to the I.js instance. 

Every `source` function receives a function as the sole argument. Use this I.js-provided function to send your variable through the hooks, to the DOM. 

Perhaps the easiest example of this is the clock demo. This function will send the current time every second using `setInterval`:

```JavaScript
function(next) {                // 'next' emits data to the instance
    setInterval(function() {
        next(new Date())
    }, 1000)                    // invokes 'next' every second with the updated time
}
```

###### String

A string passed in as the `source` assumes you're binding a DOM element. It must contain first the DOM method, like 'click' or 'mouseover', and after that it must contain the CSS Selector id, like '#myelement'. The two must be separated by a single space, à la [Backbone.js Views](http://backbonejs.org/#View-events). 

Your string, therefore, should look like:

```
"click #myelement"
``` 

###### Object

An object passed in as the `source` assumes you're binding a PubNub Stream. It must correspond to the following structure:

```
{
    pubnub: {
        subscribe_key: '<pubnub-subscribe-key>',
        channel: '<pubnub-channel>'
    }
}
```

##### `capture`

The CSS Selector for an element which will be `.val()`'d each time your `source` emits. 

Useful for binding text inputs to buttons, for example.

##### `hooks`

I.js Hooks are used to modify data en-route to the DOM. The object passed here must correspond to the structure of the data passed through to the template. Properties referenced here must also exist in the template.

Every hook function is passed the data itself as the sole argument. This function's return value will be passed along instead to the DOM. 