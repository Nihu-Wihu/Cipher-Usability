# Cipher Usability Project (Girls Who Code Project)

Demo --> 

![Screenshot of the Cipher Usability web app](screenshot.png)

### How This Builds Upon Previous Courses
This project refines and expands upon the core programming skills I developed in earlier Girls Who Code tracks:
- **Modular Functions & Code Organization (from my CYOA Game Project):** In my [Choose Your Own Adventure Game](Add-GitHub-Link-Here), I organized complex screen logic into reusable functions (`showScreen1()`, `showCat()`). Here, I refactored raw cipher logic into clean, dedicated functions (`encryptOrDecrypt()` and `wraparound()`) to make the code easier to read, debug, and maintain.
- **Expanded Character Sets & Usability (from my Programming Caesar's Cipher Project):** Building directly on my [Programming Caesar's Cipher Project](Add-GitHub-Link-Here)—which handled uppercase letters, numbers, and basic punctuation—this version imports Python's `string` library to support the full 94-character keyboard set (`ascii_lowercase`, `ascii_uppercase`, `digits`, and `punctuation`) while preserving spaces for multi-word messages.
- **Web Development & Hosting (from my Personal Website / HTML & CSS Track):** Using the HTML, CSS, and GitHub Pages deployment skills from my [Web Development Project](Add-GitHub-Link-Here), this script can be hosted as an interactive browser tool.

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