# Control Flow & Switch Statements

**Tera** offers clean inline arrow syntax for rapid single-line statements alongside traditional block syntax for multi-line logic.

---

## 1. Conditional Statements (`if/else`)

You can write conditional branches using either a concise inline form or a traditional block form:

### Inline Form
```javascript
if: x > 5 => print("Greater!") else: print("Smaller!");
```
### Block Form
```javascript
if (x > 5) {
    print("Greater!");
} else {
    print("Smaller!");
}
```

## 2. Loops (while)Similarly, while loops support both inline and block structures:  

### Inline Form:
```javascript
while: x > 0 => x = x - 1;
```
### Block Form:
```javascript
while (x > 0) {
    x = x - 1;
}
```

## 3. Built-in I/O (`print` & `input`)

Tera provides standalone built-in functions for handling console input and output streams:

* **`print(...)`**: Outputs values to the console.
* **`input(prompt)`**: Displays an optional prompt string to the user and captures the input.

### Input Examples

```javascript
// Direct assignment with input capture
let x: input("add here");
print(x);

// Re-assigning typed variables with user input
let name: "Guest" => string;
name = input("Enter your name here");
print("Hello, " + name + "!");
```

## 4. Switch Statements (switch)
Tera uses a traditional JavaScript-style switch statement for evaluating a single expression against multiple potential cases. The break keyword is used to exit the switch block and prevent fall-through execution:
```javascript
let status: 200 => int;

switch (status) {
    case 200:
        print("OK!");
        break;
    case 404:
        print("Not Found!");
        break;
    case 500:
        print("Server Error!");
        break;
    default:
        print("Unknown status code");
        break;
}
```

## 5. Full Sample Program (main.tera)
Here is how everything comes together in a complete Tera program:

```javascript
// Variable and array declarations
let threshold: 5 => int;
let numbers: [1, 2, 3, 6, 8] => arr[int];

// Function declaration
fn process(num: int) => int {
    if: num > threshold => print("Above threshold!") else: print("Below threshold!");
    return num * 2;
}

// Processing array elements
let i: 0 => int;

while (i < numbers.length) {
    let current: numbers[i];
    let result: process(current) => int;
    print(result);
    i = i + 1;
}
```
