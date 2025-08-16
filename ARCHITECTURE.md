# Architecture Overview

This project is a single-file C++ console application designed for simplicity and clarity.

## Source Layout
- `Hotel.cpp`: Contains `main()` and all program logic
- `Hotel.exe`: Optional prebuilt Windows binary

## Runtime Flow
1. Prompt user for initial inventory quantities (Rooms, Pasta, Burger, Noodles, Shake, Chicken)
2. Enter a loop that shows a menu and reads a numeric choice
3. Handle the choice via a `switch (choice)` with cases 1–8
4. For cases 1–6:
   - Read the requested quantity
   - Validate availability (`Q* - S* >= quant`)
   - If sufficient, update `S*` (sold) and `Total_*` (revenue)
   - If not, display remaining stock for that item
5. Case 7: print a full report of quantities and totals per item and the overall total
6. Case 8: exit the program
7. Loop repeats after each action until exit

## State and Variables
For each item, the following integers are maintained:
- `Q*`: initial quantity (inventory)
- `S*`: sold/rented quantity
- `Total_*`: revenue for that item

For example, for rooms: `Qrooms`, `Srooms`, `Total_rooms`.

## Control Structure
The menu loop uses a label and `goto` to repeat. While unusual in modern C++, this keeps the example compact. A structured alternative would be a `while (true)` loop with `break` on exit.

## Error Handling and Input
- Input is read using `std::cin >>` into integers
- Non-numeric input will put `cin` into a failed state and stop further input processing
- Out-of-range menu choices fall into the `default` case and print a helpful message

## Extensibility
Areas that are straightforward to improve without changing behavior:
- Replace `goto` with a loop and extract each case into a function
- Introduce a struct/class for `Item` containing `name`, `pricePerUnit`, `initialQty`, `soldQty`, `totalRevenue`
- Load items and prices from a config file (JSON/TOML) and generate the menu dynamically
- Add persistence: write current state to disk and load on startup
- Add input validation helpers to guard against invalid input

## Pricing Model
Prices are hardcoded in the switch cases:
- Rooms 100, Pasta 100, Burger 10, Noodles 30, Shake 20, Chicken 50

To change prices, update the corresponding `Total_* += quant * price` expressions in `Hotel.cpp`.