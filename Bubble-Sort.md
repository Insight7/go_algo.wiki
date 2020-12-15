# Bubble sort
Bubble sort is the simplest sorting algorithm.

It is in-place sorting algorithm means it does the sorting in the given array only.

The idea is to repeatedly sort all adjacent element by swapping them in correct order until you have a completely sorted array.

```go
for i := 0; i < n-1; i++ {

	isSwappingDone = false
	for j := 0; j < n-i-1; j++ {
		if array[j] > array[j+1] {
			Swap(&array[j], &array[j+1])
			isSwappingDone = true
		}
	}
	if !isSwappingDone {
		break
	}
}
```

One more interesting function here is the `Swap` function.
We have various method to swap.

## Swapping two values

Simplest one
```go
func Swap(a *int, b *int) {
	temp := *a
	*a = *b
	*b = temp
}
```

Without using the temp variable

```go
a = a^b
b = a^b
a = a^b
```
Similar approach can be taken with `/` `*` and `+` `-`

The issue here is we cannot divide with zero and `+` `-` can lead to buffer overflow 

The XOR will also fail when `a=b`


## Complexity

Worst case : **O(n<sup>2</sup>)**

Best case  : **O(n)**

Space      : **O(1)**

In-place   : **Yes**

### Links
[Tutorial point wiki link](https://www.tutorialspoint.com/data_structures_algorithms/bubble_sort_algorithm.htm)

[swap without temp variable](https://www.geeksforgeeks.org/swap-two-numbers-without-using-temporary-variable/)