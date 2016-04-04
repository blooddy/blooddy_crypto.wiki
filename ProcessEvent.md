An [[object|Process]] dispatches an `ProcessEvent` object when asynchronous operation is completed.

Name | Value
:--- | :---
Package	| `by.blooddy.crypto.events`
Name | `class ProcessEvent`
Inheritance| `ProcessEvent` → `Event` → `Object`

Static properties
-----------------
Name | Description
:--- | :---
`const COMPLETE:String` | The `ProcessEvent.COMPLETE` constant defines the value of the type property of a `complete` event object.
`const ERROR:String` | The `ProcessEvent.ERROR` constant defines the value of the type property of a `error` event object.

Static Methods
--------------
Name | Description
:--- | :---
`encode(image:BitmapData, filter:uint=0):ByteArray` | Creates a PNG-encoded byte sequence from the specified `BitmapData`. Used `BitmapData.encode()`, if posible.
`encodeBytes(bytes:ByteArray, width:uint, height:uint, filter:uint=0):ByteArray` | Creates a PNG-encoded byte sequence from the specified `ByteArray`.

Constructor
--------------
Name | Description
:--- | :---
`ProcessEvent(type:String, bubbles:Boolean=false, cancelable:Boolean=false, data:*=null)` | Creates `ProcessEvent` object.

Properties
----------
Name | Description
:--- | :---
`var data:*` | Contains the reference to the result data.