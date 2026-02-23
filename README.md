# Notes
So, I was dealing with some issues where Git decided to use my personal email+github account for authentication.

As you might have seen in the Discord, I spent quite some time trying to get it working.

I was not able to, and decided to manually configure Git to use it, and reopened this file.

I then saw that all of my edits since yesterday had disappeared.

I don't have the time nor patience to record again when it took me 5 takes to get through this,
so I'm just going to edit what I do have to be about the same.
# Tasks
1. 
> Use Big O Notation to describe the time complexity of an algorithm that takes $4N + 16$ steps.
Since Big O notation only cares about how an algorithm scales in time complexity, the notation would be $O(N)$.
2. 
> Use Big O notation to describe the time complexity of an algorithm that takes $2N^2$ steps.
Since Big O notation only cares about how an algorithm scales in time complexity, the notation would be $O(N^2)$.
3. 
> Use Big O notation to describe the time complexity of the following function,
> which returns the sum of all numbers of an array after the numbers have been doubled:
(pseudocode has been converted for ease of reading)
```haskell
double_then_sum :: Num n => [n] -> n
double_then_sum array
|	doubled_array = []
|	for number in array
|	|	doubled_array = doubled_array ++ [number * 2] -- append operation, O(1)
|	sum = 0
|	for number in doubled_array -- FIFO access iteration, O(1)
|	|	sum += number
|	return sum
-- or...
double_then_sum = foldl (+) 0 . map (*2)
```

`double_then_sum` invokes a constant, then linear, then constant, then linear time complexity,
if it is a well-defined datatype.
Because it repeatedly invokes an `append` operation and is read from front-to-back,
we could assume it holds a static reference to the front and back elements,
and because we don't declare its initial size, it must be able to grow as needed.
This happens to line up well with a FIFO (queue) interface with a LinkedList (head + tail) implementation.
In such a case, the notation should be $O(N)$.

If we assume we only hold a reference to the first element, this will run in $O(N^2)$ time,
as appending an element will take linear time while being invoked a linear amount of times.
$O(N) \times O(N) = O(N^2)$

If we assume that this is a C-style array, we can no longer know the time complexity,
due to virtual paging being out of our control. We would need to resize an unknown number of times.
Thus, we will assume we are using Lists instead of Arrays.

Thus, the answer should be $O(N)$ steps in either $O(N)$ time or $O(N^2)$ time, ignoring caching.

4. 
> Use Big O notation to describe the time complexity of the following function,
> which accepts an array of strings and pirnts each string in multiple cases: (rewriting for clarity)
```haskell
multiple_cases :: [String] -> Void
multiple_cases array = do
|	for string in array
|	|	print upcase string
|	|	print downcase string
|	|	print capitalize string
```

This algorithm is dependent on three other algorithms. I'll write some pseudocode implementations for each.
```haskell
toUpcase   :: Char -> Char -- O(1)
toDowncase :: Char -> Char -- O(1)
isSpace    :: Char -> Boolean -- O(1)

upcase string = do
|	buf = copy string -- MUST use buf in order to be pure, as the usage in provided example suggests it is
|	for i = 0; i < len buf; i += 1
|	|	buf[i] = toUpcase buf[i]
|	return buf
-- or...
upcase = map toUpcase

downcase :: String -> String
downcase string = do
|	buf = copy string
|	for i = 0; i < len buf; i += 1
|	|	buf[i] = toDowncase buf[i]
| return buf
-- or...
downcase = map toDowncase

capitalize :: String -> String
capitalize string = do
|	-- even with lookbehinds, this shouldn't run slower than N time.
|	-- you can instead optimize with "state flags" processed as you read through to guarantee linear time.
|	-- example impl, fairly conservative with what counts
|	
|	state_wordSep = true
|	buf = copy string
|	for i = 0; i < len buf; i += 1
|	|	state_wordSep = state_wordSep or isSpace buf[i]
|	|	if state_wordSep and not isSpace buf[i]
|	|	|	state_wordSep = false
|	|	|	buf[i] = toUpcase buf[i]
-- i could probably write a state machine mutator in haskell but i don't want to right now
```
Provided that `string.capitalize` runs in at most $O(N)$ time,
(which, given that we are constructing state machines to prevent lookbehind, should be true),
the entire loop operates in $O(M)$ time,
where $M$ is the sum of the lengths of the strings in `array` as passed to `multiple_cases`.
5. 
> The next function iterates over an array of numbers, and for each number whose index is even,
> it prints the sum of that number plus every number in the array.
```haskell
every_other :: Num n => [n] -> Void
every_other arr = do
|	for index = 0; index < len arr; index += 1
| | x = arr[index]
|	|	if even index
|	|	|	for item in arr
|	|	|	|	print x + item
-- or...
every_other xs = map print $ [0..len xs] & filter even & map (xs!!) & cartesianProduct (+) xs
-- which is clearly O(N^2) by functional rules
-- or...
every_other arr = arr & gen & cross & map print
| where 
| | gen [x:_:xs] = [x:gen xs]
| | cross xs ys = [x+y | x <- xs | y <- ys]
```
Since `a[i]` is always linear time ignoring cache misses, we don't need to actually take it out of the iterator
and can simply evaluate when needed (one time total).

This function will use the inner loop $\frac N2$ times, which becomes $O(N)$.
The inner loop takes a consistent $O(N)$ operations, so the entire loop is $O(N)$ `print` calls.

However, depending on how `print` is implemented, this may go slower, due to needing to flush output buffers,
either with each call (if similar to println) or once enough is in there (if intelligent).
Performing the latter semi-asynchronously through buffer assembly-and-shipping to a write handler
would be the best performance, and while not actually affecting the time complexity of the operation (most likely),
would run SIGNIFICANTLY faster, because I/O is slow.
