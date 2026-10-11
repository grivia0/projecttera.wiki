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
## 3. `break` and `continue`

### `break`

Stops the innermost loop, or — when used inside a `switch` — stops the `switch` only.

### `continue`

Skips the rest of the current iteration and jumps to the next one. In a C-style
`for (init; cond; update)` clause the update step still runs before the next test.

Both statements are validated statically, so a misplaced one is a compile-time error,
not a runtime surprise:

| Situation | Result |
| --- | --- |
| `break` outside any loop/`switch` | `[Type Error] 'break' used outside of a loop or switch.` |
| `continue` outside any loop | `[Type Error] 'continue' used outside of a loop.` |
| `continue` directly in a `switch` (no enclosing loop) | `[Type Error] 'continue' used outside of a loop.` |

`break`/`continue` written inside a function body are checked against that function's own
loops — they never "escape" into the caller's loop.

### Example: all four loop forms

```tera
// break in a while loop
let i: 0 => int
while (true) {
  if (i == 3) {
    break
  }
  print("i =", i)
  i++
}

// continue: skip even numbers
for n: 0..9 {
  if (n % 2 == 0) {
    continue
  }
  print("odd:", n)
}

// C-style for: continue still runs the update clause
for (let k: 0 => int; k < 5; k++) {
  if (k == 2) {
    continue
  }
  print("k =", k)
}

// break inside switch exits the switch, not the enclosing loop
for s: 0..2 {
  switch (s) {
    case 1:
      print("case one")
      break
    default:
      print("default:", s)
  }
  print("after switch, s =", s)
}
```

Output:

```
i = 0
i = 1
i = 2
odd: 1
odd: 3
odd: 5
odd: 7
odd: 9
k = 0
k = 1
k = 3
k = 4
default: 0
after switch, s = 0
case one
after switch, s = 1
default: 2
after switch, s = 2
```

Notice the last block: `break` ends the `switch`, then execution continues with
`after switch, s = ...` in the enclosing loop.

### Errors

```tera
break       // [Type Error] 'break' used outside of a loop or switch.
```

```tera
continue    // [Type Error] 'continue' used outside of a loop.
```

## 4. Built-in I/O (`print` & `input`)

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

## 5. Switch Statements (switch)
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

## 6. Full Sample Program (main.tera)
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
