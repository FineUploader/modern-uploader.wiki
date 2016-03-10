Modern Uploader will be composed of two pieces: the core uploader, and a variable number of plug-ins (both custom and internally developed) that provide functionality above and beyond the core library. Among the core library and plug-ins, the library will be entirely controlled by an extensible API and/or and extensible events system. The core library will provide some events and methods. Plug-ins can extend or override core events and methods, and even events and methods provided by lower-level plug-ins. 

# Core Library
The core library will provide the most basic low-level API methods and events. Configuration will be provided by plug-ins by observing events and returning an object with appropriate configuration properties. All events will accept promissory return values so that asynchronous tasks may be used to respond. An event can be cancelled by returning `false` or rejecting a returned `Promise`. 

## API
- `add`: Allow one or more `File` or `Blob` objects.
- `remove`: Delete/remove one or more items.
- `get`: Retrieve a specific non-removed item.
- `getData`: Retrieve metadata for one or more items.
- `reset`: Reset the library to its original pristine state.
- `updateData`: Update data for one or more items.

## Events
- `onAdd`: Triggered before one or more items are added. Items added at once via the `add` method are groups together in one event.
- `onAdded`: Triggered after one or more items are successfully added. Items added at once via the `add` method are groups together in one event.
- `onRemove`: Triggered before one or more items are removed.
- `onRemoved`: Triggered after one or more items are successfully removed.
- `onReset`: Triggered before the library is reset.
- `onAfterReset`: Triggered after the library is successfully reset. 
- `onUpdateMetadata`: Triggered before one or more items' metadata are updated.
- `onUpdatedMetadata`: Triggered after one or more items` metadata are updated.


# Extending the Core Library With Plug-ins
As you can see by the list below, most of the features present in Fine Uploader will be implemented as Modern Uploader plug-ins. This dogfooding will not only strengthen Modern Uploader's plug-in architecture, but will also provide a great number of examples for 3rd-party Modern Uploader plug-in developers. Developing a custom plug-in to suit your application's specific uploading needs will be as easy as possible.


# Initial Plug-ins
TODO

## Uploader
TODO

## File input support
TODO

## Dropped file support
TODO

## Dropped folder support
TODO

## Paste to upload support
TODO

## Upload `<canvas>`
TODO

## Upload `ArrayBuffer`
TODO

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