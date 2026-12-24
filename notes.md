# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? It removes only that element and leaves the other keys unchanged, so there is a gap. After unset($event["tags"][1]) the remaining keys are 0 and 2. unset does not renumber; array_values() gives a clean list again.
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? array_filter keeps the original keys of the elements it keeps. The events with 50 or more seats are at positions 2, 3 and 4, so those keys stay. Wrapping the result in array_values() renumbers it from 0.
3. What is the PHP equivalent of JavaScript's map, filter and reduce? array_map, array_filter and array_reduce. They are functions that take the callback and the array as arguments, not methods of the array.
4. What does usort need as its second argument, and what does <=> return? It needs a comparison function that takes two elements. The spaceship operator <=> returns -1 if the left side is smaller, 0 if they are equal and 1 if the left side is larger.
5. Why is an array of records the same shape as JSON? A list of associative arrays is exactly a JSON array of objects. json_decode with true gives that shape and json_encode turns it back into text.