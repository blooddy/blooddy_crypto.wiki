Encodes and decodes binary data using [SHA-1](http://en.wikipedia.org/wiki/SHA-1) (Secure Hash Algorithm) algorithm.

Name | Value
:--- | :---
Package	| `by.blooddy.crypto`
Name | `final class SHA1`
Inheritance| `SHA1` → [[Process]] → `EventDispatcher` → `Object`

Examples
--------

###### Sync
```actionscript
import by.blooddy.crypto.SHA1;
var result:String = SHA1.hash( 'text' );
```
###### Async
```actionscript
import by.blooddy.crypto.SHA1;
import by.blooddy.crypto.events.ProcessEvent;

var sha1:SHA1= new SHA1();
sha1.hash( 'text' );
sha1.addEventListener( ProcessEvent.COMPLETE, function(event:ProcessEvent):void {
	var result:String = event.data;
	trace( result ); // async result
} );
sha1.addEventListener( ProcessEvent.ERROR, function(event:ProcessEvent):void {
	var error:Error = event.data;
	trace( error ); // async error
} );
```

Static Methods
--------------
Name | Description
:--- | :---
`hash(str:String):String` | Performs hash algorithm on a `String`. Return a `String` containing the hash value of `str`.
`hashBytes(bytes:ByteArray):String` | Performs hash algorithm on a `ByteArray`. Return a `String` containing the hash value of `bytes`.
`digest(bytes:ByteArray):ByteArray` | Performs hash algorithm on a `ByteArray`. Return a `ByteArray` containing the hash value of `bytes`.

Constructor
--------------
Name | Description
:--- | :---
`function SHA1()` | Creates a `SHA1` object.

Methods
--------------
Name | Description
:--- | :---
`hash(str:String):void` | Asynchronously performs hash algorithm on a `String`. Dispatched `String` result in `ProcessEvent`.
`hashBytes(bytes:ByteArray):void` | Asynchronously performs hash algorithm on a `ByteArray`. Dispatched `String` result in `ProcessEvent`.
`digest(bytes:ByteArray):void` | Asynchronously performs hash algorithm on a `ByteArray`. Dispatched `ByteArray` result in `ProcessEvent`.

Events
--------------
Name | Type | Description
:--- | :--- | :---
`complete` | [[ProcessEvent]] | Dispatched when success.
`error` | [[ProcessEvent]] | Dispatched when fault.