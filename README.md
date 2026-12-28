# profit-calculator

A small Go command-line program, written while learning Go. It asks for revenue, expenses and
a tax rate, then prints and saves to `file.txt`:

- **EBT** (earnings before tax) = revenue − expenses
- **profit** = EBT after tax
- **ratio** = EBT / profit

## Run

```bash
go run .
```

## Notes

Zero or negative inputs print a warning but don't stop the calculation; input validation is a
possible next step.
