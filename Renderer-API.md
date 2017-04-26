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
   alternateStream: event$     // subscribe to any other Observable instance
})
```

If you're in Meteor, and mean to apply each `mongoDiff` to Mongo, whether synchronously or async (batched, etc),
you can use the `mongoRendererFor` helper.

```
const Collections = { Chats, Users, ... }
subscribeRenderer(mongoRendererFor(Collections), {
   mode: 'async'
   xform: action$ => action$.delay(100).retry(2)   
```

This builds up a function which does roughly the following: 

```
Antares.subscribeRenderer(({ action, mongoDiff }) => {
    // The mongoDiff object, available after every action, contains enough information to
    // apply the reducer's diffs to a Mongo database.. First we pluck off those interesting fields.
    if (mongoDiff) {
        let { id, collection, upsert, updateOp } = mongoDiff

        // Do the actual imperative update to the database
        Collections[collection].update(id, updateOp, { upsert })
    }
})
```