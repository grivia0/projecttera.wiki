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
Because an array like nums is explicitly typed as arr[int], Tera automatically infers the extracted value type when you access an element, meaning you don't need to write an explicit static annotation unless you want to[cite: 1]:

```javascript
// Type 'int' is inferred automatically from nums
let first: nums[0];

// Can still be written explicitly if desired:
let second: nums[1] => int;
```

## 3. Array Methods
Tera inherits standard JavaScript-style array methods for manipulation and inspection[cite: 1]:

```javascript
nums.push(4);
let total: nums.length => int;
```