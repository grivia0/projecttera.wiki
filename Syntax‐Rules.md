# Operators, Strings & Syntax Rules

This section covers core syntax conventions, equality operators, template literals, and comments in **Tera**.

---

## 1. Equality Operators

Tera supports both loose and strict equality operators, adhering closely to JavaScript semantics:

* **`==` (Loose Equality):** Performs type coercion if necessary before comparing.
* **`===` (Strict Equality):** Compares both value and type without coercion.

```javascript
let a: 5 => int;
let b: "5" => string;

if (a == b) => print("Loose match!");   // Evaluates to true
if (a === b) => print("Strict match!"); // Evaluates to false
```

## 2. Semicolons & Line Endings
Semicolons (;) are completely optional at the end of statements[cite: 1]. Tera uses automatic line-termination handling, but you can still use explicit semicolons to separate multiple statements on a single line:
```javascript
let x: 10 => int          // Valid without semicolon[cite: 1]
let y: 20 => int;         // Valid with semicolon[cite: 1]

let a: 1 => int; let b: 2 => int // Multi-statement line[cite: 1]
```

## 3. Strings & Template Literals
Tera supports single quotes ('), double quotes ("), and template literals using backticks (`) with string interpolation via ${expression}:
```javascript
let greeting: 'Hello' => string;
let name: "Tera" => string;

let full: `${greeting}, ${name}!` => string; // Evaluates to "Hello, Tera!"[cite: 1]
```

## 4. Comments
Tera supports standard JavaScript comment syntax for documenting your code:
```javascript
// Single-line comment

/*
  Multi-line
  block comment
*/
```