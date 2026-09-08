Welcome to the Tera Programming Language WikiTera is a modern programming language designed with JavaScript-like ergonomics and expressive, type-driven syntax choices. Its core feature is type-first directional assignment using the arrow operator (=>), supporting both concise single-line expressions and traditional block constructs.  Quick StartGet up and running with Tera instantly:Hello World & Basic VariablesVariables use a directional pattern (let <identifier>: <expression> => <type>):  JavaScriptlet greeting: 'Hello' => string;
let name: "Tera" => string;
let full: `${greeting}, ${name}!` => string; // "Hello, Tera!"

print(full);
Running a Quick FunctionTera supports both traditional multi-line function blocks and concise inline lambda-style declarations:  JavaScript// Inline Expression Function
let add: (a: int, b: int) => (a + b) => int;

// Standard Block Function
fn process(num: int) => int {
    if: num > 5 => print("Above threshold!") else: print("Below threshold!");
    return num * 2;
}
Language Features at a GlancePrimitives & Arrays: Explicit typing for integers, strings, booleans, floats, and typed collections (arr[int], arr[string]) with automatic type inference upon indexing.  Dual Syntax Control Flow: Offers clean inline arrow syntax (if: condition => action) alongside traditional block syntax for if/else conditions and while loops.  Equality Operators: Supports both loose (==) with type coercion and strict (===) equality matching.  Flexible Line Endings: Semicolons are optional thanks to automatic line-termination handling. 