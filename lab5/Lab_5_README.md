# Lab 5 — Classification of C Functions by Arguments and Return Values

**Handout:** `OS_5_lab.pdf`

## Introduction

This lab classifies C functions according to two properties: whether they receive arguments and whether they return a value to the caller. Understanding these properties helps us design reusable functions and understand data passing and program control flow.

## Objectives

- Implement the four function categories independently.
- Understand parameters, arguments, return types and the `return` statement.
- Compare direct printing with returning a value to the caller.
- Record a technical summary of the observations, as requested in Section IV of the handout.

## Type 1 — Without Arguments and Without Return Value

**Suggested source filename:** `type1.c`

```c
#include <stdio.h>

void print_something(void) {
    printf("No arguments and No return!\n");
}

int main(void) {
    print_something();
    return 0;
}
```

```bash
cat type1.c
gcc type1.c -o type1
./type1
```

**Expected output:**

```text
No arguments and No return!
```

**Technical observation:** The function has a `void` parameter list and a `void` return type. It receives no arguments and sends no value back to `main()`. It produces visible output through the side effect of calling `printf()`.

**Evidence:** [Attach screenshot of source, successful compilation and actual output.]

## Type 2 — Without Arguments but With Return Value

**Suggested source filename:** `type2.c`

```c
#include <stdio.h>

int get_fixed_number(void) {
    return 42;
}

int main(void) {
    int n = get_fixed_number();
    printf("Got: %d\n", n);
    return 0;
}
```

```bash
cat type2.c
gcc type2.c -o type2
./type2
```

**Expected output:**

```text
Got: 42
```

**Technical observation:** The function requires no arguments, but returns the integer 42 to its caller. `main()` receives the returned value, stores it in `n` and prints it. The function itself does not need to print the result.

**Evidence:** [Attach screenshot of source, successful compilation and actual output.]

## Type 3 — With Arguments and Without Return Value

**Suggested source filename:** `type3.c`

```c
#include <stdio.h>

void print_sum(int a, int b) {
    printf("Sum is: %d\n", a + b);
}

int main(void) {
    print_sum(5, 3);
    return 0;
}
```

```bash
cat type3.c
gcc type3.c -o type3
./type3
```

**Expected output:**

```text
Sum is: 8
```

**Technical observation:** The function accepts two integer arguments, 5 and 3, through its parameters `a` and `b`. It calculates and prints their sum but returns no value to the caller. The result is output through `printf()`, not through a `return` expression.

**Evidence:** [Attach screenshot of source, successful compilation and actual output.]

## Type 4 — With Arguments and With Return Value

**Suggested source filename:** `type4.c`

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(5, 3);
    printf("Result: %d\n", result);
    return 0;
}
```

```bash
cat type4.c
gcc type4.c -o type4
./type4
```

**Expected output:**

```text
Result: 8
```

**Technical observation:** The function receives two integer arguments and returns their sum. The returned integer is stored in `result` by the caller. Separating the calculation from printing makes the function reusable in other expressions or calculations.

**Evidence:** [Attach screenshot of source, successful compilation and actual output.]

## Section IV — Required Summary of Observations with Technical Details

| Function | Parameters | Return type | Expected output | Actual output |
|---|---|---|---|---|
| `print_something(void)` | None | `void` | No arguments and No return! | [Record] |
| `get_fixed_number(void)` | None | `int` | Got: 42 | [Record] |
| `print_sum(int a, int b)` | Two integers | `void` | Sum is: 8 | [Record] |
| `add(int a, int b)` | Two integers | `int` | Result: 8 | [Record] |

The four examples demonstrate that argument passing and returning a value are independent properties. A `void` return type means that the function does not return a value, even if it prints text. A parameter list of `(void)` explicitly declares that no arguments are accepted. In the two functions with parameters, the integer arguments are passed by value, meaning the parameters receive copies of the argument values. The `return` statement ends a function's execution and, for a value-returning function, passes its result back to the caller. Type 3 and Type 4 both calculate 8, but Type 3 prints the result directly whereas Type 4 returns it for the caller to use.

The `return 0;` in `main()` is separate from the return types of the example functions: it reports successful program termination to the operating system. An empty parameter list `()` in older C declarations does not always specify the number of arguments; `(void)` is the explicit no-argument form.

## Conclusion

The four function categories illustrate different ways to receive data, perform an action and return results. Choosing a suitable function signature improves modularity and makes C programs easier to understand and reuse.

## Documentation checklist

The handout explicitly asks for a technical summary of observations. The following evidence is recommended to support that summary:

- [ ] Four separate C source files (use your actual filenames if different).
- [ ] Successful compilation and execution screenshots for each example.
- [ ] Expected and actual output comparison.
- [ ] Technical summary of observations and conclusion.

**Note:** The filenames are suggestions because the handout does not specify them. The outputs above are expected results from the handout, not verified results from your Kali VM. Complete the exercises and replace the placeholders with your actual evidence before submission.
