# Arrays & Type Inference

Arrays in **Tera** follow the same directional assignment pattern, supporting typed collections and automatic type inference upon indexing.

---

## 1. Declaration & Typed Arrays

You can declare collections with explicit type definitions using the `arr[type]` syntax:

```javascript
// Explicitly typed array holding integers
let nums: [1, 2, 3] => arr[int];

// Array of strings
let names: ["Tera", "Cat"] => arr[string];
```

## 2. Indexing & Type Inference
Because an array like nums is explicitly typed as arr[int], Tera automatically infers the extracted value type when you access an element, meaning you don't need to write an explicit static annotation unless you want to:

```javascript
// Type 'int' is inferred automatically from nums
let first: nums[0];

// Can still be written explicitly if desired:
let second: nums[1] => int;
```

## 3. Array Properties & Inspection

Tera provides convenient built-in properties for inspecting arrays and collections:

* `x.leng`: Returns the length of the array (equivalent to JS `.length`).
* `x.first`: Retrieves the first element of the array.
* `x.last`: Retrieves the last element of the array.
* `x.isEmpty`: Returns a boolean check (`true` or `false`) indicating whether the array has no elements.

## 4. Array Methods
Tera inherits standard JavaScript-style array methods for manipulation and inspection:

### 1. `.leng`
Gets the number of elements in the array (property, not a method).
```javascript
let arr: [10, 20, 30] => arr[int]
let l: arr.leng
print(l) // Output: 3
```

### 2. `.asString()`
Converts the array to a string representation.
```javascript
let arr: [1, 2, 3] => arr[int]
let s: arr.asString()
print(s) // Output: 1,2,3
```

### 3. `.at(index)`
Returns the element at the specified index (supports negative indexing like standard JavaScript `at`).
```javascript
let arr: [100, 200, 300] => arr[int]
let val: arr.at(1)
print(val) // Output: 200
```

### 4. `.join(separator)`
Joins all elements of an array into a string using the provided separator (defaults to `,`).
```javascript
let arr: ["a", "b", "c"] => arr[string]
let j: arr.join("-")
print(j) // Output: a-b-c
```

### 5. `.rmv(index)`
Removes and returns the element at the specific index from the array in-place.
```javascript
let arr: [10, 20, 30] => arr[int]
let removed: arr.rmv(1)
print(removed) // Output: 20
```

### 6. `.push(...args)`
Appends new elements to the end of the array.
```javascript
let arr: [1, 2] => arr[int]
arr.push(3, 4)
print(arr.asString()) // Output: 1,2,3,4
```

### 7. `.shift()` / `.rmShift()`
Removes the first element from an array and returns it.
```javascript
let arr: [10, 20, 30] => arr[int]
let first: arr.shift()
print(first) // Output: 10
```

### 8. `.merge(otherArray)`
Concatenates another array to the current one and returns the new combined array.
```javascript
let a1: [1, 2] => arr[int]
let a2: [3, 4] => arr[int]
let combined: a1.merge(a2)
print(combined.asString()) // Output: 1,2,3,4
```

### 9. `.copyIn(otherArray)`
Creates a shallow copy combining elements using the spread syntax behavior (`[...obj, ...other]`).
```javascript
let a1: [1, 2] => arr[int]
let a2: [3, 4] => arr[int]
let copied: a1.copyIn(a2)
print(copied.asString()) // Output: 1,2,3,4
```

### 10. `.flat()`
Flattens nested arrays.
```javascript
let arr: [[1, 2], [3, 4]] => arr[arr[int]] // (or untyped/inferred)
let flattened: arr.flat()
print(flattened.asString()) // Output: 1,2,3,4
```

### 11. `.slice(start, end)`
Extracts a section of an array and returns a new array.
```javascript
let arr: [10, 20, 30, 40] => arr[int]
let sub: arr.slice(1, 3)
print(sub.asString()) // Output: 20,30
```

### 12. `.splice(start, deleteCount, ...items)`
Changes the contents of an array by removing or replacing existing elements and/or adding new elements in-place.
```javascript
let arr: [1, 2, 5] => arr[int]
arr.splice(2, 0, 3, 4) // Insert 3 and 4 at index 2
print(arr.asString()) // Output: 1,2,3,4,5
```