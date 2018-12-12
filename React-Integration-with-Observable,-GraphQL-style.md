There are a couple of approaches you can take to populate a React Component Tree when working with an Antares `agent`, or an instance of `Observable`.

The first option is to make use of a central state manager like Redux, and filter the agent's actions through the store. The store will then stay up-to-date, and you can use the `react-redux` Connect component to render the component tree as derived from the store.

```jsx
import { agent } from 'antares-protocol'

const store = createStore((state={tick:null}, {payload}) => ({ tick: payload })

const fiveSeconds = interval(1000).pipe(
  map(i => ({type: 'tick', payload: i})),
  take(5)
)
agent.addFilter(({ action }) => store.dispatch(action))
agent.subscribe(fiveSeconds);

const Timer = ({ tick }) => (<h1>Tick { tick }</h1>)
const App = connect(s => s)(Timer)

const rootElement = document.getElementById("root");
ReactDOM.render(<Provider store={store}><App/></Connect>, rootElement);
```

This [CodePen](https://codesandbox.io/s/mmmpv5l9n8) has the above code. The data flows:

`Observable > store > connect > UI components`

# Local
The more component-local option is when you have an `Observable` for example, as a result from querying an endpoint using `ajaxStreamingGet` which returns records from a REST endpoint such as `/users` as an Observable. One thing the GraphQL community identified as important is for components to locally manage their loading states, so the convention of a component receiving `{ data, loading, error }` props is the one we're going to use. Basically, we'll use the `toProps` operator of Antares to turn an Observable of data items into an Observable of `{ data, loading, error }` objects. In the case of multiple data notifications, the final data item will be the one in the `data` field by default, but this is customizable by passing a different aggregator (reducer) function.

Here there are Observables representing two kinds of timers, a short one-off one like a Promise, and an open-ended one like an Observable.

```js
const finite = after(4000, () => 4)
const infinite = interval(5000).pipe(
  map(i => (i + 1) * 5)
);
```

We render two timers, each with their own reference to their observable, but we map them through toProps..

```js
import { toProps } from 'antares-protocol'
<Timer observable={finite.pipe(toProps())} />
<Timer observable={infinite.pipe(toProps())} />

```

Now, inside the Timer component, we can use the wonderful `useObservable` hook (hooks are still alpha at the time of this writing) to make the Timer component, which is a pure functional one, update with the `{ data, loading, error }` props:

```js
import useObservable from "react-observable-hook";

const Timer = ({ observable }) => {
  const result = useObservable(observable, () => ({
    loading: false
  }));
  const { data, loading, error } = result || {};

  return (<div>
      Seconds elapsed: {loading ? "⏳" : ""} { data }
  </div>)
}
```

This [CodePen](https://codesandbox.io/s/v6ln99zmx0) illustrates this approach.

# Closing Thoughts

Which do you like better? When should components have less to do, and an app be more centralized? Or when should components be as self-contained as possible? Either way, eventually you will need a bridge between React components that want singular instances of props, and the world/our users/the network, which deliver us information over time. Increasingly Promises are an insufficient abstraction, and Observables fill that hole- so it's good to be able to work with them!
