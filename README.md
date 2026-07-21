# JavaScript Notes
## Introduction (8-10 minutes)
Build mental models that sit beneath all of JavaScript, Node, React and Next also use other contemporary languages like Golang, Rust, and even Haskell.

Foundation > Deep dive into core 5 pillars of the hard parts of JavaScript: 
+ high order functions
+ closure
+ async
+ oop
+ type coercion

Recent features that extend each the 5 pillars:
+ immutable array methods
+ promise aborts
+ big integers
+ class private and static fields

Full Model of Modern JavaScript:
+ Write clean, readable and resilient code
+ Autonomously tackle any new feature, tool or codebase

# How JavaScript Executes Code
### The Playwright & The Stage
"Imagine JavaScript is a theater director putting on a play. Before a single actor steps onto the stage to speak a line, the director reads through the entire script to make sure all props and actors are present. That’s JavaScript executing code!"

## Topic 1: The Execution Context (The Two Phases)
When JavaScript runs your file, it creates an environment to run it in called the Execution Context. Think of this as the "container" or "stage" where code is evaluated. JavaScript never just runs code top-to-bottom on the first try. It always does it in 2 Phases:

### Phase 1: The Memory Creation Phase (The "Setup")
•	What JS Does: Skims the entire file top-to-bottom without executing any code.
•	Goal: Allocate space in memory for all variables and functions.

The Rules:
+ For `var` variables ‭$\rightarrow$‬ It stores the name and sets its value to undefined.
+ For `let` & `const` ‭$\rightarrow$‬ It stores the name, but keeps it uninitialized in the Temporal Dead Zone (TDZ) (you can't touch it yet!).
+ For `function` declarations ‭$\rightarrow$‬ It stores the entire function definition in memory.

💡 Teacher Tip: 
This phase explains Hoisting! Hoisting isn't code physically moving to the top of your file; it's just JS setting up memory before it executes line 1.

### Phase 2: The Code Execution Phase (The "Performance")
•	What JS Does: Starts back at line 1 and runs the code sequentially, top-to-bottom.
•	Goal: Assign actual values to variables and execute function calls.

### Step-by-Step Walkthrough for the Classroom
`var teacher = "Alex";
let subject = "JavaScript";

  function sayHello() {
    console.log("Welcome class!");
  }
`

Walk them through Phase 1 (Memory Creation):
•	JS sees `var` teacher ‭$\rightarrow$‬ Memory: teacher = undefined
•	JS sees `let` subject \rightarrow Memory: subject =
•	JS sees `function sayHello` ‭$\rightarrow$‬ Memory: sayHello = function definition

Walk them through Phase 2 (Code Execution):
•	Line 1: `teacher = "Alex" ` ‭$\rightarrow$‬ Updates memory: teacher = "Alex"
•	Line 2: `subject = "JavaScript" ` ‭$\rightarrow$‬ Updates memory: subject = "JavaScript"
•	Lines 4-6: JS skips the function definition because it was already stored!


### Global Execution Context
Know what happens when a script runs (memory creation phase vs. code execution phase)
### Call Stack
Understand how JS keeps track of function calls (LIFO - Last In, Last Out)
### Scope and Scope Chain
Ability to differentiate betweel global, function, and block scope (var, let/const), and how JS looks "upward" to find variables

