# Output

Here we'll describe how is rendered the output of a cell evaluation in the HTML page.

## Widget and Renderer
The `notebook.front.Widget` has three main points to spot:
* it extends `Iterable[Node]` which can be thought as a `NodeSeq`
* it defines a `toHtml` function that returns the HTML to be printed in the resulting page
* it has a `++` function that allow chaining


A `notebook.front.Renderer` is just defining how to get a `NodeSeq`...

## Repl ouput as Widget

In the `Repl` implementations, the cell code sent to the server is evaluated in the `evaluate` function.
This function is responsible of a lot of things, but we'll focus on the *rendering* and *widgets* parts.

The last value returned by the repl will be implicitly converted to a `Widget` instance, by first being converted to a `notebook.front.Renderer` using type classes (defined in the `notebook.front.Renderer` companion). The general one is of course the `anyValAsItself` implicit conversion.

Then `notebook.front.Widget.fromRenderer` will do the rest.

## Conclusion
Based on that, we can understand that if a cell code returns a `Widget` instance, no conversion will be needed and the `toHtml` value will be rendered.

But also, we know that wathever value is returned it will be converted to a `Widget` (text at the very least). Hence returning a `NodeSeq` will be injected as HTML.

## Where 
The `notebook.front.widgets` **package object** (in the _common_ module, the `package.scala` file) there are some example of usefule `Widget`s implementations available.

# Reactivity
Now we can elaborate on the reactivity of such output.

In the notebook, the reactivity is mainly achieved using two components bound through web-sockets [ws://.../observable](ws://.../observable).

## Connection (RxScala)
A `notebook.Connection` instance is a wrapper around the concepts of `Observable` and `Observer`. These are themselves wrapping the `rx` components.

The main features brought by a connection are:
* allows some data of a certain type to transit (`Connection` has a type parameter `T`)
* `biMap` that allows changing the type in the connection
* `-->` that takes another `Connection` that will be notified when the calling one emits (see also `<--` and `<-->`)

### JBus
This `JBus` object defines some helpful functions to communicate with the outside world in JavaScript, or more preciselly Json and Web-Socket.

The function that is interesting us here is `createConnection` that will create a connection where `JsValue` will transit.

When a message comes in, it will be directy forwarded to the browser thru the Web-Socket (via `JSBusState.publish`).

## DataConnector (Connection + Codec)
A `notebook.front.DataConnector` is the component binding a `Codec` (_Output_ <-> `JsValue`), a `Connection` of `JsValue`s and a `Connection` of _Output_.

**This will be very handy when willing to connect _data_ to JsValue to be sent to the browser using JBus.**

There are several type of `DataConnector`. The higher level abstraction is `IOSingleConnector[I, O]`.

#### IOSingleConnector[I, O]
This connector will take an input of type `I` and create a `Connection` of type `O` from it.

This `Connection[O]` will be connected (`biMap`) with a `Connection[JsValue]`.

So, from the server side we can send an `I` to a connector that will be subsequently converted it to an `O` and then send a `JsValue` version of it.

#### IODataConnector[I, O]
It's simply a `IOSingleConnector[Seq[I], Seq[O]]`. So the connection will accept a serie of `I`s and send the `JsArray` representation to the browser.

#### DataConnector[T]
Okay no differntiation between input and output.

#### SingleConnectedWidget and DataConnectedWidget[T]
Finally, the `SingleConnectedWidget` and `DataConnectedWidget` **traits** are the combination of a `DataConnector` and a `Widget`.

Hence they will take some data and use them to create an HTML representation. This output can also react on the `Connection` created on the data.

> **IMPORTANT**: In order to better react on the changes made in the connection, the web socket is used to send the data to the browser, then _knockout.js_ takes over thanks to `Observable`.

## `widgets.scopedScript` and Knockout.js

### Knockout.js
Knockout.js is a popular javascript library that brings the reactivity over stream of data to the javascript world. Hence it allows a `Observable`s to be created and then subscribed to.

Such observable structure is defined in the `observable.js` file that will allow the creation of stream directly connected to Web Socket listening to events it knows about (`id` based).

### `widgets.scopedScript`
This scala function takes simply the coode to be evaluated in `scopedEval` (see below) and the Json object to be passed as the context.

The passed Json object typically contains 
* the initial values to be used initially in the javascript
* a `valueId` being the `dataConnection.id` from a `DataConnector` → allows the usage of `Observable.makeObservable(valueId)` in javascript to register to this id and tell it to knockout.js.

### `Observable.scopedEval`
`Observable` has an important function `scopedEval` that takes a `<script>` tag contained in a `Widget.toHtml` value and pass some information that can be used within the script: 
* the Json object passed in `scopedScript` that will be injected using `with`.
* the HTML container element
* the `req` **function** that can be used to declare **dependencies** and a code using them plus the information above.

This is handled in the `output_area.append_html` js function.

# Example

In the following example extracted from the `package.scala` file, we can see:
* we have a widget, so we can print html
* we have a connector so we can connect a String with it Json representation. The flow of `String`s is coming out of `dataConnection` that can be used to have a knockout observable on it.
* we have `req` that will ask for the deps `observable` and `knockout` so the binding in `<p>` can be applied via `ko.applyBindings` to which we bind the stream of data

> **IMPORTANT**: So this `out` function create a `Widget` printing a `<p>` element in the DOM. 
> This widget object has the `apply` function that, each time it'll be called with a new `String`: 
> * the String value will be _converted_ to Json 
> * sent over the connection 
> * sent over the web socket 
> * caught by the Observable
> * caught by the binding which changes the text in the `<p>`

Note: `formatToCodec` is an helper that converts a Play `Format` into a `Codec`.

```scala
  def out = new SingleConnectedWidget[String] {
    implicit val codec:Codec[JsValue, String] = formatToCodec(Format.of[String])

    lazy val toHtml = <p data-bind="text: value">{
      scopedScript(
        """
            |req(
            |['observable', 'knockout'],
            |function (O, ko) {
            |  ko.applyBindings({
            |      value: O.makeObservable(valueId)
            |    },
            |    this
            |  );
            |});
        """.stripMargin,
        Json.obj("valueId" -> dataConnection.id)
      )}</p>
  }
```

# Playground

This extension of the mechanism explained above to accept predefined javascripts and snippets.

But more importantly, it will create the Observable on the data automatically and call the required function on it → see `playground.coffee`.

TODO: explain in more details -_-"