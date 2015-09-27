### asCallback()

Returns: Function

`i.asCallback()` will return a callback function suitable for any other API that accepts callbacks.  

Note that these are not 'Node-style' callbacks; they only accept one argument - the data itself.

Here's an example of using JQuery to load an AJAX response and pipe it directly to your i.js instance: 

```JavaScript
    var test = i({
        id: "test",
        template: '{{value}}',
        source: function(next) {
            next({ value: '<img src="loading.gif">' });   // Use something here while the user waits
        }
    });

    $.get( "http://<path-to-rest-endpoint>", test.asCallback());  // Assume the endpoint returns { value: 'Hello World' }
```

### cleanup()

Call `i.cleanup()` to unsubscribe from your `source` and unbind your elements. 

For example: 

```JavaScript
    var element = i(options);
    
    element.cleanup();
```

No further action needed.