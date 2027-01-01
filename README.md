# 💻 C++ Practice & Fun Experiments

> A personal collection of foundational C++ programs, number/array utilities, ciphers, Morse code tools, and creative console experiments.

![C++](https://img.shields.io/badge/C++-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Files](https://img.shields.io/badge/Programs-25-orange?style=flat-square)

---

## Core C++ Programs

| File | Description |
| :--- | :--- |
| [`binary_to_decimal_conversion.cpp`](binary_to_decimal_conversion.cpp) | Converts a binary number to its decimal equivalent |
| [`Compute_Power.cpp`](Compute_Power.cpp) | Computes the power of a base raised to an exponent |
| [`diamond_number_pattern.cpp`](diamond_number_pattern.cpp) | Prints a symmetric diamond made of ascending digits |
| [`Even_Odd.cpp`](Even_Odd.cpp) | Checks whether an integer is even or odd |
| [`largestsmallest.cpp`](largestsmallest.cpp) | Finds the largest and smallest values from input |
| [`leap_year.cpp`](leap_year.cpp) | Determines whether a given year is a leap year |
| [`Palindrome.cpp`](Palindrome.cpp) | Checks whether an input is a palindrome |
| [`reverse_forward_array.cpp`](reverse_forward_array.cpp) | Displays an array in forward and reverse order |
| [`shifting_through_array.cpp`](shifting_through_array.cpp) | Demonstrates shifting operations across an array |
| [`Volume_Calculator.cpp`](Volume_Calculator.cpp) | Calculates volumes of common 3D geometric shapes |

## Fun & Experimental (`Fun/`)

| File | Description |
| :--- | :--- |
| [`Fun/ascii_art.cpp`](Fun/ascii_art.cpp) | Interactive 2D canvas ASCII art editor with save support |
| [`Fun/morse.cpp`](Fun/morse.cpp) | Bidirectional text ↔ Morse code encoder and decoder |
| [`Fun/morsecode.cpp`](Fun/morsecode.cpp) | Extended Morse code translator with symbol support (`#`, `*`, `|`) |
| [`Fun/-- --- .-. ... . . -- --- .-. ... .`](Fun/--%20---%20.-.%20...%20.%20.%20--%20---%20.-.%20...%20.) | Encoded Morse code puzzle file |
| [`Fun/password_checker.cpp`](Fun/password_checker.cpp) | Evaluates password strength in C++ |
| [`Fun/Password_Checker.py`](Fun/Password_Checker.py) | Evaluates password strength in Python (case, digits, symbols) |
| [`Fun/lightyear_to_km.cpp`](Fun/lightyear_to_km.cpp) | Converts astronomical distances from light-years to kilometers |
| [`Fun/encrypt_decrypt_message.cpp`](Fun/encrypt_decrypt_message.cpp) | Caesar-cipher-encoded C++ encryption/decryption puzzle |
| [`Fun/double_cryptography.cpp`](Fun/double_cryptography.cpp) | Double-key Caesar-cipher-encoded C++ puzzle |
| [`Fun/c_p.cpp`](Fun/c_p.cpp) | Console prank simulating a classic Windows blue screen |
| [`Fun/f_update_9.cpp`](Fun/f_update_9.cpp) | Encoded fake progress/update console animation puzzle |
| [`Fun/p_f.cpp`](Fun/p_f.cpp) | Animated terminal loading bar demo |
| [`Fun/v_p.cpp`](Fun/v_p.cpp) | Fake virus countdown console prank |
| [`Fun/key_spam.cpp`](Fun/key_spam.cpp) | Prints randomized characters to the console in a loop |
| [`Fun/pop_window.cpp`](Fun/pop_window.cpp) | Windows-only prank script that opens multiple `cmd` windows |

> **Note:** Several files inside `Fun/` are intentionally obfuscated or written as lighthearted console pranks (such as `pop_window.cpp`). Inspect any prank script before running it.

## Sample Outputs

**`diamond_number_pattern.cpp` (`5`)**
```text
    1
   123
  12345
 1234567
123456789
 1234567
  12345
   123
    1
```

**`binary_to_decimal_conversion.cpp` (`10110`)**
```text
Enter a binary number: Decimal: 22
```

**`Fun/morse.cpp` (`1` → `HELLO WORLD`)**
```text
Choose an option (1- Encode, 2- Decode): Enter the text to encode:
Morse Code: .... . .-.. .-.. --- / .-- --- .-. .-.. -..
```

## Build & Run

```bash
g++ -std=c++17 binary_to_decimal_conversion.cpp -o bin2dec
./bin2dec
```

For the Python password checker:
```bash
python3 Fun/Password_Checker.py
```

## Author

**Emrul Hossain** — [@6emrulhossain9](https://github.com/6emrulhossain9)
