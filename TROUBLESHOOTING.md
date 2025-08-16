# Troubleshooting

## "g++: command not found" or "cl is not recognized"
Install a C++ compiler:
- Linux: your distro's package manager (e.g., `sudo apt install g++`)
- macOS: Xcode Command Line Tools (`xcode-select --install`) or Homebrew (`brew install gcc`)
- Windows: MinGW (`mingw-get`) or Visual Studio (MSVC)

## Permission denied when running `./hotel`
Make the binary executable: `chmod +x hotel`. Then run `./hotel`.

## Program skips input or stops responding
- Enter integers only; non-numeric input causes `std::cin` to enter a failed state
- If this happens, restart the program and provide numeric values

## Ordering fails with message "Only X ... remaining"
Requested quantity exceeds remaining stock. Order a smaller quantity or restock by restarting and entering larger initial quantities.

## Windows: `Hotel.exe` does not run
- Ensure you are on a compatible architecture (32/64-bit)
- If the included `Hotel.exe` fails, recompile from source on your machine

## Output formatting looks tight or lacks spaces
This is expected from the current console messages. Functionality is unaffected. Consider contributing improvements to message formatting.