## Raw Lens?

What I mean by "raw lens" is a Lens constructed via its constructor instead of a `nanoscope` method. The main benefit of doing this is to **create Lenses that focus on a sub-part of an object without access to that object directly**.

For example, we could peer into the second element of an array in this manner, using `nanoscope.index`:

```js
var arr = [1, 2, 3, 4];
var lens = nanoscope(arr).index(1);

lens.get();
// #=> 2
```

However, what if we don't have access to `arr`? What if we want a generic Lens into the second element _of any array imaginable_? This is where the `Lens` constructors come in:

```js
var lens = new nanoscope.IndexedLens(1);

lens.view([1, 2, 3, 4]).get();
// #=> 2
```

This is a bit more verbose, but very powerful -- with this functionality, it becomes possible to create reusable Lenses that don't care about their input. In the same sense that `nanoscope` allows us to perform a wide array of operations on any single input, raw Lenses allow us to perform the same operation on a wide array of inputs.

Note: The chainable utility functions of `nanoscope` all use these "raw Lenses" under the hood. Below is a reference list of which functions map to which Lenses internally.

### Raw Lens List

#### `nanoscope.FilterLens`
##### Utility function counterpart: `filter`
##### Example
```js
var lens = new nanoscope.FilterLens(function (elem) {
    return (elem % 2 === 0);
});
```

#### `nanoscope.IndexedLens`
##### Utility function counterpart: `index`
##### Example
```js
var lens = new nanoscope.IndexedLens(2);
```

#### `nanoscope.SliceLens`
##### Utility function counterpart: `slice`
##### Example
```js
var lens = new nanoscope.SliceLens(0, 5);
```

#### `nanoscope.PathLens`
##### Utility function counterpart: `path`
##### Example
```js
var lens = new nanoscope.PathLens('a.b');
```

#### `nanoscope.PluckLens`
##### Utility function counterpart: `pluck`
##### Example
```js
var lens = new nanoscope.PluckLens(['a', 'b']);
```


#### `nanoscope.Optional`
##### Utility function counterpart: `catch`
##### Example
```js
var lens = new nanoscope.Optional(
    Getter.fromLens(new IdLens())
).set(10, 20);
```

#### `nanoscope.Compose`
##### Utility function counterpart: `compose`
##### Example
```js
var lens = new nanoscope.Compose(
    new IndexedLens(1),
    new IndexedLens(0)
);
```

#### `nanoscope.ConjunctiveLens`
##### Utility function counterpart: `and`
##### Example
```js
lens = new nanoscope.ConjunctiveLens(
    new PathLens('foo'),
    new PathLens('bar')
);
```

#### `nanoscope.DisjunctiveLens`
##### Utility function counterpart: `or`
##### Example
```js
lens = new nanoscope.DisjunctiveLens(
    new PathLens('foo'),
    new PathLens('bar')
);
```

#### `nanoscope.MultiLens`
##### Utility function counterpart: none
##### Example
```js
var lens = new MultiLens([
    new IndexedLens(0),
    new IndexedLens(1)
]);
```