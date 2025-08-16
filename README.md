# Hotel Management System (Console C++)

A simple, interactive C++ console application for managing a small hotel's room inventory and in-house food orders. The program tracks available quantities, validates orders against stock, and produces a detailed sales and revenue report.

## Features
- Track inventory for rooms and menu items: pasta, burger, noodles, shake, chicken
- Validate each order against remaining stock and show friendly messages on insufficient stock
- Accumulate per-item revenue and compute overall revenue
- Show a detailed report of quantities (had, sold, remaining) and collections at any time
- Cross-platform: build with any standard C++ compiler (e.g., g++)

## Requirements
- A C++ compiler (g++/clang++ on Linux/macOS, MSVC or MinGW on Windows)

## Build and Run
### Linux/macOS (g++)
```bash
g++ -std=c++11 -O2 -Wall -Wextra -o hotel Hotel.cpp
./hotel
```

### Windows (MinGW)
```bash
g++ -std=c++11 -O2 -Wall -Wextra -o hotel.exe Hotel.cpp
hotel.exe
```

### Windows (MSVC Developer Command Prompt)
```bat
cl /EHsc /W4 /O2 Hotel.cpp /Fe:hotel.exe
hotel.exe
```

Note: The repository may include a prebuilt `Hotel.exe` intended for Windows. If you are on Linux/macOS, compile from source as shown above.

## Usage at a Glance
1. On start, enter initial quantities for each item (rooms, pasta, burger, noodles, shake, chicken)
2. Choose a menu option (1-8)
3. For options 1-6, enter the quantity to sell/rent. The app validates availability and updates totals
4. Use option 7 any time to display the detailed sales and revenue report
5. Use option 8 to exit

## Menu Options
1. Rooms
2. Pasta
3. Burger
4. Noodles
5. Shake
6. Chicken
7. Information about sales and collections (report)
8. Exit

## Pricing (hardcoded in code)
- Rooms: 100 per room
- Pasta: 100 per unit
- Burger: 10 per unit
- Noodles: 30 per unit
- Shake: 20 per unit
- Chicken: 50 per unit

## Example Session
```text
	 Quantity of items we have!
 Rooms available : 10
 Quantity of pasta : 50
 Quantity of burger : 40
 Quantity of noodles : 40
 Quantity of shake : 35
 Quantity of chicken : 20
			 Please select from menu options!
 1.Rooms
 2.Pasta
 3.Burger
 4.Noodles
 5.Shake
 6.Chicken
 7.Information about sales and collections
 8.Exit
		 Enter your choice! 2

		 Enter the quantity of pasta you want 3

		3Pasta is the order

			 Please select from menu options!
 ...
		 Enter your choice! 7

		 Details of sales and collections
 Number of rooms we had : 10
 Number of rooms we gave for rent : 0
 Number of rooms remaining : 10
 Total rooms collections : 0
 Number of pasta we had : 50
 Number of pasta we gave for rent : 3
 Number of pasta remaining : 47
 Total pasta collections : 300
 ...

		 Overall total of collections 300
```

## Design Overview
- Single source file `Hotel.cpp` with `main()` as the entry point
- State is tracked with three groups of integers per item:
  - Q*: initial quantities (inventory provided at startup)
  - S*: sold/rented quantities accumulated over time
  - Total_*: revenue totals per item
- A simple loop displays a menu, handles input via a `switch`, and repeats until exit

## Known Limitations
- No persistence: data exists only for the duration of the program
- Limited input validation: non-numeric input will cause `cin` to fail; enter integers only
- Hardcoded prices and items; no configuration or dynamic pricing
- Minimal console UI; spacing/wording of some messages is terse

## Roadmap Ideas
- Persist data to file (save/load)
- Add more robust input validation and error handling
- Configurable menu items and prices (e.g., via JSON/TOML)
- Replace `goto` with structured loops and refactor into functions/classes
- Add unit tests and CI

## Contributing
See `CONTRIBUTING.md` for how to build, style, and submit changes.

## License
No license has been specified. If you intend to share or reuse this code, please add a `LICENSE` file (MIT, Apache-2.0, etc.).