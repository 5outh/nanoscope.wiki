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

Note: The chainable utility functions of `nanoscope` all use these "raw Lenses" under the hood. Below is a reference list of which functions map to which Lenses.

### Raw Lens List

- FilterLens: `filter`
- IndexedLens: `index`
- SliceLens: `slice`
- PathLens: `path`
- PluckLens: `pluck`
- Optional: `catch`
- Compose: `compose`
- ConjunctiveLens: `and`
- DisjunctiveLens: `or`

The last one is a bit different:

- MultiLens: Never used directly, but used in several places to focus on multiple places in a structure. A `MultiLens` accepts an array of Lenses as an argument and focuses on each of their foci simultaneously.