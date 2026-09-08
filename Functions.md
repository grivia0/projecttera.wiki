# Functions (Dual Syntax)

**Tera** supports both traditional multi-line function blocks and concise inline lambda-style declarations.

---

## 1. Standard Block Functions

For multi-line logic, Tera uses a traditional block structure that explicitly defines the return type using the arrow operator[cite: 1]:

```javascript
fn add(a: int, b: int) => int {
    return $a+b$;
}
```

## 2. Inline Expression Functions
For rapid, concise operations, Tera supports inline lambda-style function declarations:

```javascript
let add: (a: int, b: int) => (a + b) => int;
```