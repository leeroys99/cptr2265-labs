# Lab 14 - Code Smells

1. **Long Method:** The `doIt()` method handles fees, fines, taxes, dates, and report formatting. It should be separated into smaller methods.

2. **Duplicate Code:** The 10% discount calculation is repeated for multiple permit types.

3. **Magic Numbers:** Parking rates, discounts, and fines are hardcoded instead of using named constants.

4. **Poor Naming:** Names like `doIt`, `x`, `v`, and `d` make the code difficult to understand.

5. **Global Variables:** `TOTAL`, `COUNT`, and `ERRS` are global variables, making the program harder to maintain and test.

6. **Long Parameter List:** The `Permit` constructor and `create_permit()` method require 12 parameters, making them harder to use and maintain.