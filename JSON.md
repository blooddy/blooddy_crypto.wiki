The `JSON` class lets applications import and export data using JavaScript Object Notation ([JSON](http://en.wikipedia.org/wiki/JSON)) format.

Name | Value
:--- | :---
Package	| `by.blooddy.crypto.serialization`
Name | `final class JSON`
Inheritance| `JSON` → [[Process]] → `EventDispatcher` → `Object`

Examples
--------

###### Sync
```actionscript
import by.blooddy.crypto.serialization.JSON;
var result:Object = JSON.parse( '{o:0}' );
```
###### Async
```actionscript
import by.blooddy.crypto.serialization.JSON;
import by.blooddy.crypto.events.ProcessEvent;

var json:JSON = new JSON();
json.parse( '{o:0}' );
json.addEventListener( ProcessEvent.COMPLETE, function(event:ProcessEvent):void {
	var Object = event.data;
	trace( result ); // async result
} );
json.addEventListener( ProcessEvent.ERROR, function(event:ProcessEvent):void {
	var error:Error = event.data;
	trace( error ); // async error
} );
```

Static Methods
--------------
Name | Description
:--- | :---
`stringify(value:*):String` | Returns a <code>String</code>, in JSON format, that represents an ActionScript value. Used native <code>JSON.stringify</code>, if possible.
`parse(value:String):*` | Accepts a JSON-formatted String and returns an ActionScript Object that represents that value. Used native <code>JSON.parse</code>, if possible.

Constructor
--------------
Name | Description
:--- | :---
`function JSON()` | Creates a `JSON` object.

Methods
--------------
Name | Description
:--- | :---
`stringify(value:*):void` | Asynchronously returns a <code>String</code>, in JSON format, that represents an ActionScript value. Dispatched JSON string in <code>ProcessEvent</code>.
`parse(value:String):void` | Asynchronously accepts a JSON-formatted String and returns an ActionScript Object that represents that value. Dispatched ActionScript Object in <code>ProcessEvent</code>.value.

Events
--------------
Name | Type | Description
:--- | :--- | :---
`complete` | [[ProcessEvent]] | Dispatched when success.
`error` | [[ProcessEvent]] | Dispatched when fault.