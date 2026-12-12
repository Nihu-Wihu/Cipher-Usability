# Cipher Usability Project (Girls Who Code Project)

Demo --> https://nihu-wihu.github.io/Cipher-Usability/

### Project Requirements
This project includes:
- Importing the `string` library to access lowercase letters, uppercase letters, numbers, and keyboard symbols.
- An opening message with the user that describes what the program will do and lists all valid characters.
- User input for the `initialMessage`, the `key` (0 to 93), and the `mode` (`encrypt` or `decrypt`).
- A `for` loop that cycles through each character in the `initialMessage`.
- A conditional statement that preserves spaces and unsupported characters so multiple-word messages work seamlessly.
- Custom functions `encryptOrDecrypt()` and `wraparound()` to handle index shifting and boundary wraparound cleanly.
- Printing the final `shiftedMessage` for the user.

### Extensions
- **Full Keyboard Character Support:** Upgraded the character pool using `string.ascii_lowercase`, `string.ascii_uppercase`, `string.digits`, and `string.punctuation` so passwords and complex sentences can be encrypted without losing case sensitivity or symbols.
- **Additional Usability & Cipher Features:** *(Optional: Add any extra features you build in here, such as a `while` loop to run again, input validation for the key, or Atbash cipher support!)*

### Attributions
- **Girls Who Code** project.
- This code is inspired by *Cracking Codes with Python: An Introduction to Building and Breaking Ciphers* by Al Sweigart (BSD Licensed).
