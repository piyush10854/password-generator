Random Password Generator

---

Overview of the Project

This project is a simple, command-line Random Password Generator written in Python. It allows users to quickly generate a secure and randomized password based on their specified criteria for small letters, capital letters, numbers, and symbols. The generated password is a combination of these elements, shuffled randomly to ensure a high level of security.

---

Features

* Customizable Length: The user defines the total length of the password by specifying the count for each character type.
* Mixed Character Set: Passwords are created using a combination of:
    * Small (lowercase) letters.
    * Capital (uppercase) letters.
    * Numbers.
    * Symbols.
* Randomized Order: The characters are randomly shuffled before being combined, ensuring a truly unpredictable and strong password.

---

Technologies/Tools Used

| Tool | Description |
| :--- | :--- |
| Python 3.x | The primary programming language used. |
| `random` module | Used for selecting random characters and shuffling the final password list. |

---

Steps to Install & Run the Project

The project consists of a single Python script. No external dependencies are required beyond a standard Python installation.

1. Save the Code

Save the provided code into a file named `password_generator.py`.

2. Open Terminal/Command Prompt

Navigate to the directory where you saved the file.

3. Run the Script

Execute the script using the Python interpreter:

```bash
python passwordGenerator.py

Instructions for Testing
After running the script, follow the on-screen prompts to generate a password:

Welcome Message: You will first see the welcome message:

welcome to random password generator
Input Prompts: The script will ask you four questions in sequence:

how many small letters would you like in your password?

how many Capital letters would you like in your password?

how many numbers would you like in your password?

how many symbols would you like in your password?

Enter Desired Counts: Enter an integer (e.g., 4) for each prompt.

View Output: The script will then print the final, randomly generated password, for example:

your password is *y4K@9xZ
You can test by inputting different combinations of counts to verify the password's length and composition.


If you need any adjustments to the content or want me to create a **Python file** with the script, just let me know!