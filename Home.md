Welcome to the haskell-time-series wiki!

### Design considerations
* Pretty clear that not all time-types from _Hourglass_ make sense as a time-stamp for time-series, and for those that make sense, they might internally be handled differently
* As a consequence a type-class is needed to identify and properly handle those _Hourglass_ time types (_cf_ `TimeStamp` type-class) and the time-series type constructor should be `Series t a`, not just `Series a`
* Less clear is the use of `TimeStamp` as a context/constraint. I am so far resisting the temptation to use it as a constraint for the declaration `data Series t a = Series (M.Map t a)`. I agree with the accepted view that having a constraint in data type declaration is not good practice as it forces the use of the constraint for every function that uses a `Series t a`, but the current implementation is not ideal either: nothing prevents me from replacing `create :: TimeStamp t => [t] -> [a] -> Series t a` with `create :: (Ord t, Eq t) => [t] -> [a] -> Series t a`, and succeed at compilation, as long as the resulting time-series does not require any `TimeStamp` functionality at some other point.
* Possible solution: `TimeStamp` constraints definitely needs to be enforced at time-series creation, so perhaps write a `IsSeries` type-class equipped with all creation methods (`create`, `createUnsafe`, `fromTuples` etc...) only. Otherwise leave it as it is, and have TimeStamp type-class as a constraint, wherever a time-series is being created, although the function creating the time-series might not explicitly need TimeStamp functionalities

### Performance
Currently implemented with Data.Map, i.e. binary search tree performance. Alternatives : Data.Vector