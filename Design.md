Modern Uploader will be composed of two pieces: the core uploader, and a variable number of modular plugins (both custom and internally developed) that provide functionality above and beyond the core library. Among the core library and other plugin modules, the library will be entirely controlled by an extensible API and/or and extensible events system. The core library will provide some events and methods. Plugins can extend or override core events and methods, and even events and methods provided by lower-level plugins. 

# Core Library
The core library will provide the most basic low-level API methods and events. Configuration will be provided by plugins by observing events and returning an object with appropriate configuration properties. All events will accept promissory return values so that asynchronous tasks may be used to respond. An event can be cancelled by returning `false` or rejecting a returned `Promise`. 

## Methods
- A constructor function will accept an array of plugins to load. The order of these plugins is important, as it will dictate the order in which they are loaded.
- `add`: Allow one or more objects. The type of object is not important to the core library. Other modules will focus on handling one or more specific types of objects.
- `remove`: Delete/remove one or more items.
- `get`: Retrieve a specific non-removed item.
- `getData`: Retrieve metadata for one or more items.
- `updateData`: Update data for one or more items.
- `reset`: Reset the library to its original pristine state.
- `on`: Register a listener for a specific event.
- `onAll`: Register a listener for all events.


## Events
- `addGroup`: Triggered before an entire group of items are added. This is fired the individual `add` events,  and will only be triggered when more than one item is submitted to the library via the `add` method at once.
- `add`: Triggered before one or more items are added. Items added at once via the `add` method are groups together in one event.
- `added`: Triggered after one or more items are successfully added. Items added at once via the `add` method are groups together in one event.
- `addedGroup`: Triggered after a group of items are successfully added. This will only be triggered when more than one item is submitted to the library via the `add` method at once.
- `remove`: Triggered before one or more items are removed.
- `removed`: Triggered after one or more items are successfully removed.
- `reset`: Triggered before the library is reset.
- `afterReset`: Triggered after the library is successfully reset. 
- `updateData`: Triggered before data associated with one or more items metadata has been updated.
- `updatedData`: Triggered after data associated with one or more items has been updated.
- `allModulesLoaded`: Triggered when all plugins/modules (including the core library) are ready to be used. Any one-time configuration items specific to each module can be returned in response to this event. Configuration should be contained in a single object, and per-plugin configuration should be namespaced under a property that matches that plugin's name.

### The `Event` object
Each registered event handler will be passed an `Event` object with the following properties:
- `type` (read-only): The event name.
- `phase` (read-only): "capturing" or "bubbling".
- `cancelled` (read-only): `true` or `false`.
- `returnValue` (read-only): Data returned by previous handlers.
- `parameters`: Data set by previous handlers during the capturing phase.

Handlers may return `false` to cancel the event, `null` or `undefined` to ignore the event, data needed by other plugins via an `Object`, or a `Promise` that will cancel the event on `reject` or provide a return value on `resolve`.

# Extending the Core Library With Plugins
As you can see by the list below, most of the features present in Fine Uploader will be implemented as Modern Uploader plugins. This dogfooding will not only strengthen Modern Uploader's plugin architecture, but will also provide a great number of examples for 3rd-party Modern Uploader plugin developers. Developing a custom plugin to suit your application's specific uploading needs will be as easy as possible.

Plugins will depend on and use the core API and events to accomplish more complex high-level tasks. In order to do this, plugins will usually add to or override these methods and events as well. Plugins will be registered in a specific order. Events will flow through these plugins, starting with the core library (or the plugin that created the event). Any plugin can cancel the operation associated with an event or mutate the data passed to subsequent plugins. Once an event has reached the last plugin, it will then flow back up until it reaches the plugin that triggered the event (or the core library, if no plugin triggered the event). 

Each plugin that receives an event in this bubbling phase can influence the return value passed to previous/lower-level plugins or cancel the operation associated with the event. Whether the event is flowing down or up, each plugin will be able to determine if the event has been cancelled before taking further action to influence the parameters passed to the subsequent plugin (capturing phase) or return value passed to the previous plugin (bubbling phase).

Configuration will be provided as a response to events. Initial one-time configuration is to be provided by responding to the plugin's `moduleLoaded` event, and dynamic configuration will be returned in response to other more specific events.

## Plugin Interface
All plugins must meet the specifications outlined in this section.

### Methods
- Each plugin must support a constructor function, such that an instance of the plugin can be created by called `new SomePlugin()`.
- `load`: Called by the core module to initialize the plugin. Plugin may return nothing (`undefined`/`null`) to indicate success, or `false` to indicate failure. A `Promise` may also be returned.

### Properties
These should probably be implemented as [getter functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get) to ensure they are constant.
- `name`: Plugin name.
- `version`: Plugin version.

# Initial Plugins
While custom plugins can be developed for Modern Uploader (and this will be strongly encouraged), a set of critical internally-developed and maintained plugins will accompany the core library. Each of these "base" plugins will focus on a specific feature.

## Base Uploader
The uploader plugin will be responsible for sending one or more `File` or `Blob` objects to a specific endpoint or endpoints. It exposes an API and a set of events that facilitates uploading items that have already been submitted to the core library.

The core `add` event is observed by the upload plugin so that it can receive useful per-item configuration returned from other plugins observing this event regarding an added file. It can also react to items added by queuing them immediately, if desired. Expected configuration includes a boolean indicating if this item should be immediately queued or not. 

### Methods
- `cancel`: Stop a file that is in progress or waiting to be uploaded.
- `cancelAll`: Prevent all files from being uploaded.
- `queue`: Adds an item to the upload queue. Once an available connection is free, a request will be sent to the appropriate endpoint. A failed item may be re-queued for a new upload attempt using this method.
- `queueAll`: Adds all valid items to the upload queue. Once an available connection is free, a request will be sent to the appropriate endpoint for each item. A failed item may be re-queued for a new upload attempt using this method.

### Events
- `progress`: Triggered periodically as an item is uploading.
- `upload`: Triggered before an upload request is sent. A configuration object containing the destination endpoint, custom headers, the desired request method, custom request parameters, the parameter name for the file itself and a boolean indicating whether this will be multipart encoded or not is expected from an event handler.
- `uploading`: Triggered just after an upload request has been sent.
- `uploadSuccess`: Triggered when an upload request completes favorably.
- `uploadFailure`: Triggered when an upload request has failed.
- `cancel`: Triggered before an item is cancelled.
- `canceled`: Triggered after an item has been cancelled.
- `queue`: Triggered before an item is added to the uploads queue.
- `queued` Triggered after an item is added to the uploads queue.

### One-time configuration
```javascript
uploader: {
   maxRequests: 3
}
```

The maximum allowable number of concurrent HTTP requests (the `maxRequests` option) can be supplied as configuration to this plug-in by an `allModulesLoaded` event observer. The default value is described above.

## Message logger
The logger plug-in establishes a base set of message logging behaviors. This plug-in (like all other plug-ins) can be overridden or extended by another logging plug-in if desired. It simply delegates to the `console` object for all logging needs when a `log` event is handled (which can be triggered by any module). In this sense, it is a passive module. The `console` method called depends on the type of message. For example, an `error` message is logged using `console.error` (if available, otherwise `console.log` with an '[ERROR]' prefix on the message text). Another logging plug-in that extends or replaces this one may, for example, send all error log messages to some server for further processing by observing the same event.

The message logger plug-in supports the following levels, ordered by severity:

1. debug
2. info
3. warn
4. error 

### Methods
none

### Events
none

### One-time configuration
```javascript
logger: {
   logAllEvents: false, // true to log all triggered events at debug level
   minimumLevel: 'info', // null to disable logging entirely
   pluginInfo: true, // include information about the associated plug-in in the message
   timestamp: true
}
```

The a number of options can be supplied as configuration to this plug-in by an `allModulesLoaded` event observer. The default values are described above.

## File input support
In order for users to select one or more files via a file chooser dialog, an `<input type="file">` _must_ be used. When this element is selected, the OS-specific dialog will open and the files selected by the user will be added to the instance of the library. This initial module will provide an API for creating file input elements that are wrapped such that they can be easily styled. A number of options/attributes can be specified on each individual file input to control behaviors such as multiple file selection. Furthermore, these file inputs will be monitored for changes. When one or more files are selected, they will be added using the core `add` method. 

### Methods
- `createFileInput`: This will return an `<input type="file">` element. It can be optionally modified (by passing a boolean parameter) and made invisible such that it can be easily styled with a wrapper element. Other attributes to be attached to the file input may also be passed in as properties in a JavaScript object. Boolean attributes must be paired with a boolean value. When one or more files are selected, they will be passed to the associated uploader instance. Groups are respected such that multiple files selected at once are all passed to `add` together.

### Events
none

### One-time configuration
none

## Dropped file/folder support
Accepts an element which is then monitored for dropped files. Multiple elements can be monitored - 1 per API call. 

### Methods
- `addDropZone`: Accepts an HTML element to monitor for drop events. Optionally handles dropped folders as well (where supported). Each dropped file is added to the uploader. Groups are respected as well, like the file input module. 

### Events
- `dragOver`: Triggered when an item is dragged over one of the drop zones.
- `dragOut`: Triggered when an item is dragged outside of one of the drop zones.
- `dropped`: Triggered when a file, files, or folder are dropped in one of the drop zones. The zone will be specified, as well as the specific element when the drop event occurred. 

### One-time configuration
none

## Paste to upload support
Accepts an element which is then monitored for pasted files. Multiple elements can be monitored - 1 per API call. 

### Methods
- `watchForPastedFiles`: Accepts an HTML element to monitor for paste events. Each pasted file is added to the uploader. Groups are respected as well.

### Events
- `filePasted`: Triggered when a file is pasted into one of the watched elements.

### One-time configuration
none

## Upload `<canvas>`
This is a passive module (similar to the logger) that converts added `<canvas>` elements to `Blob` objects when they are passed into the core `add` method. It does this by returning the converted `Blob` when it detects that the added item is a `<canvas>` element.

### Methods
none

### Events
none

### One-time Configuration
none

## Upload `ArrayBuffer`
This is yet another passive module (similar to the logger and `<canvas>` modules) that converts added `ArrayBuffer` objects to `Blob` objects when they are passed into the core `add` method. It does this by returning the converted `Blob` when it detects that the added item is an `ArrayBuffer`.

### Methods
none

### Events
none

### One-time Configuration
none

## Scaled image uploader
TODO

## Chunk uploader
TODO

## S3 uploader
TODO

## Azure uploader
TODO

## Failed upload handler (auto/manual retry)
TODO

## File size validator
TODO

## File type validator
TODO

## File count validator
TODO

## Image validator
TODO

## Image preview generator
TODO

## UI w/ flexible templating
TODO

## Uploader pause/resume
TODO

## File deleter
TODO

## Filename editor
TODO

## Form support
TODO

## Initial file list support
TODO