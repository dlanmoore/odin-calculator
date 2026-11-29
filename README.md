# Calculator
A web-based calculator coded with HTML, CSS, and JavaScript.\
Developed as a part of the curriculum for [The Odin Project](https://theodinproject.com).

## Features:
- Basic Arithmetic: Perform addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`) using the built-in `operate()` function.
- Decimal Support: Allow decimal calculations with validation to prevent multiple decimal points being entered into the same number.
- Answer Storage: Store the previous calculation inside the `ans` variable, allowing users to reuse their last answer with the `Ans` button.
- Clear Screen: Reset the current calculation using the `Clear` button without removing the previously stored answer.
- Delete Input: Remove the most recently entered digit, decimal point, or operator using the `Delete` button.
- Decimal Precision: Limit displayed calculation results to six decimal places using the `DECIMAL_LIMIT` constant and `formatNum()` function.
- Keyboard Support: Perform calculations using keyboard input, including number keys, arithmetic operators, `Enter`, `Backspace`, and `Escape`.

#

Hosted at [dylanmoore.uk](https://calc.dylanmoore.uk)
