# Contributing

Thanks for your interest in improving this project! This guide explains how to set up your environment, propose changes, and follow the coding conventions.

## Getting Started
1. Fork the repository
2. Clone your fork
3. Create a new branch for your change: `git checkout -b feature/short-description`

## Build
- Linux/macOS (g++): `g++ -std=c++11 -O2 -Wall -Wextra -o hotel Hotel.cpp`
- Windows (MinGW): `g++ -std=c++11 -O2 -Wall -Wextra -o hotel.exe Hotel.cpp`
- Windows (MSVC): `cl /EHsc /W4 /O2 Hotel.cpp /Fe:hotel.exe`

## Run
- Linux/macOS: `./hotel`
- Windows: `hotel.exe`

## Coding Guidelines
- Prefer clear, descriptive variable and function names
- Favor structured control flow over `goto`
- Validate user input and handle errors gracefully
- Keep functions short and focused; extract repeated logic
- Enable warnings (`-Wall -Wextra`) and aim for zero warnings

## Proposed Improvements
If you are refactoring or adding features, consider:
- Replacing globals with a struct/class to group item state
- Loading items/prices from configuration
- Adding persistence (save/load), unit tests, and CI
- Improving console UX and messages

## Submitting Changes
1. Ensure the program builds and runs without warnings
2. Update documentation as needed (README, USAGE, ARCHITECTURE)
3. Commit using a clear message, e.g., `feat: add configurable prices`
4. Open a pull request with a clear description and screenshots/logs if helpful

## License
No explicit license is included. If you intend to contribute under a specific license, please open an issue to discuss adding a `LICENSE` file.