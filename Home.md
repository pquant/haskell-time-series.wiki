Welcome to the haskell-time-series wiki!

### Design considerations
* Pretty clear that not all time-types from _Hourglass_ make sense as a time-stamp for time-series, and for those that make sense, they might internally be handled differently
* As a consequence a type-class is needed to identify and properly handle those _Hourglass_ time types (_cf_ `SeriesTime` type-class) and the time-series type constructor should be `Series t a`, not just `Series a`
* Less clear is the use of `SeriesTime` as a context/constraint. I am so far resisting the temptation to use it as a constraint for the declaration `data Series t a = Series (M.Map t a)`. I agree with the accepted view that having a constraint in data type declaration is not good practice as it forces the use of the constraint for every function that uses a `Series t a`, but the current implementation is not ideal either: nothing prevents me from replacing `create :: SeriesTime t => [t] -> [a] -> Series t a` with `create :: (Ord t, Eq t) => [t] -> [a] -> Series t a`, and succeed at compilation, as long as no `SeriesTime` functionality is being called at some other point.
* Possible solution: `SeriesTime` constraints definitely needs to be enforced at time-series creation, so perhaps write a `SeriesClass` type-class equipped with all creation methods (`create`, `createUnsafe`, `fromTuples` etc...) only

### Performance
Currently implemented with Data.Map, i.e. binary search tree performance