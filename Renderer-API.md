A renderer is a function which receives a special argument:
```js
const s3Renderer = ({
   action,             // the trigger for this renderer being called
   state,              // the resulting, current state of Antares.store
   iDiff,              // an RFC-6902 style patch object of what changed
   mongoDiff           // a MongoDB update operation to patch the old state to the new
}) => /* do some s3 stuff, according to the diff
```

Any such function you subscribe will fire on every event in the Action Stream `action$`.

`subscribeRenderer` takes a renderer function, and an optional config object:

```
subscribeRenderer(s3Renderer, {
   mode: 'sync'                // sync or async
   xform: action$ => action$   // applies RxJS options like .filter(fn) or 
                               // .bufferWithTimeOrCount(t, n) to this diff stream
   alternateStream: event$     // subsribe to any other Observable instance
})
```