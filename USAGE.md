# Usage Guide

This guide shows how to build, run, and operate the Hotel Management System.

## Prerequisites
- A C++ compiler: g++/clang++ on Linux/macOS, or MSVC/MinGW on Windows

## Build
### Linux/macOS (g++)
```bash
g++ -std=c++11 -O2 -Wall -Wextra -o hotel Hotel.cpp
```

### Windows (MinGW)
```bash
g++ -std=c++11 -O2 -Wall -Wextra -o hotel.exe Hotel.cpp
```

### Windows (MSVC Developer Command Prompt)
```bat
cl /EHsc /W4 /O2 Hotel.cpp /Fe:hotel.exe
```

## Run
- Linux/macOS: `./hotel`
- Windows (MinGW/MSVC): `hotel.exe`

If the repository includes `Hotel.exe`, you can run it directly on Windows.

## Operating the Program
1. When prompted, enter the initial quantities for:
   - Rooms, Pasta, Burger, Noodles, Shake, Chicken
2. You will see a menu of options from 1 to 8. Enter the number for the action you want
3. For options 1 to 6, provide the quantity to sell/rent. The app validates against remaining stock
4. Option 7 prints a detailed report of quantities and total collections
5. Option 8 exits the program

## Pricing (as implemented)
- Rooms: 100 per room
- Pasta: 100 per unit
- Burger: 10 per unit
- Noodles: 30 per unit
- Shake: 20 per unit
- Chicken: 50 per unit

## Example Session
```text
	 Quantity of items we have!
 Rooms available : 5
 Quantity of pasta : 10
 Quantity of burger : 8
 Quantity of noodles : 12
 Quantity of shake : 6
 Quantity of chicken : 4

			 Please select from menu options!
 1.Rooms
 2.Pasta
 3.Burger
 4.Noodles
 5.Shake
 6.Chicken
 7.Information about sales and collections
 8.Exit
		 Enter your choice! 3

		 Enter the quantity of Burger you have 2

		2 burger is the order

		 Enter your choice! 7

		 Details of sales and collections
 Number of burger we had : 8
 Number of burger we gave for rent : 2
 Number of burger remaining : 6
 Total burger collections : 20

		 Overall total of collections 20
```

## Tips
- Enter integers only. Non-numeric input will cause input failure
- If you see a message like "Only X remaining", try ordering a smaller quantity
- Use option 7 often to monitor totals