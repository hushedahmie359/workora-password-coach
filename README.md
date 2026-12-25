# Password Coach

Password Coach is a beginner-friendly command-line password strength checker created for **Workora Cyber Security Internship Task 1**. It estimates how difficult a password would be for an attacker to guess, identifies predictable patterns, checks a basic password policy, and suggests safer improvements.

The tool is for learning and practice. It is not a replacement for professional security audits or a password manager.

## Project overview

- **`strength.py`** contains the password analysis engine. It calculates an estimate of password strength in bits, looks for common words and predictable patterns, checks policy rules, chooses an estimated guessing strategy, and produces strength advice.
- **`coach.py`** provides the command-line interface (CLI). It can ask for a password securely, rate practice passwords from a CSV file, print a summary, and optionally write a report that contains no passwords.

Password strength is shown at four levels:

- **Weak**
- **Moderate**
- **Strong**
- **Exceptional**

## Completed functions

The following six functions in `strength.py` are completed:

1. **`check_policy()`** checks the password against practical rules such as minimum length, character types, passphrase length, and whether a username appears inside it. It returns a list of problems that the user can understand.
2. **`charset_bits()`** calculates a simple character-set estimate using the character types and number of characters in the password.
3. **`find_sequences()`** finds predictable ascending or descending runs of letters or digits, such as `abc`, `XYZ`, `1234`, or `4321`.
4. **`cheapest_cover()`** combines the patterns found in a password with single-character guesses to estimate the cheapest way to cover the whole password. It returns the realistic estimate in bits and the parts used to make that estimate.
5. **`classify()`** converts a bit estimate into a strength label: Weak, Moderate, Strong, or Exceptional. A password found in the breach-practice list is always classified as Weak.
6. **`advice()`** creates short, ordered, beginner-friendly suggestions. It prioritizes breach-list matches, short passwords, predictable patterns, and password-length improvements while avoiding the password itself.

## Requirements

- Python 3.10 or newer
- No external Python packages are required

Run commands from the project folder, the directory that contains `coach.py`, `strength.py`, and `check.py`.

## Running the checks

Run the built-in test suite:

```bash
python check.py
```

The checks verify the completed password-analysis functions and should pass after `strength.py` is finished. Running tests after any code change helps show that the analysis engine still works correctly.

## Rating the practice passwords

To rate all passwords in the supplied practice file:

```bash
python coach.py --file data/practice-passwords.csv
```

The command prints each practice password's label, strength, estimated bits, estimated offline guessing time, and policy result. It does not print the actual practice passwords.

To rate one password interactively:

```bash
python coach.py
```

Typing is hidden, and you can optionally include a username to check:

```bash
python coach.py --user asha.k
```

## Optional CSV report

To save a summary of the practice-file results:

```bash
python coach.py --file data/practice-passwords.csv --report results.csv
```

The report includes labels, strength, estimates, policy details, and the identified password parts. It is designed not to contain raw passwords.

## Privacy and safety

- Use only your own passwords or the intentionally made-up files inside `data/` for practice.
- The practice datasets are for learning; real passwords or sensitive account information should not be entered into this project.
- Password Coach does not print, save, or send the raw password used for interactive analysis.
- `strength.py` stores a password only temporarily while analyzing it and uses a `Report` object that does not keep the raw password.
- Advice and CSV reports contain labels and analysis details, never the raw password or password fragments.
- Do not publish reports or passwords from real accounts. Only share reports made from practice data.

## Repository files

- `strength.py` — password analysis engine
- `coach.py` — command-line interface
- `check.py` — built-in checks
- `data/common-words.txt` — common-word practice data
- `data/breached-sample.txt` — synthetic breach-list practice data
- `data/practice-passwords.csv` — practice passwords and labels
## Screenshots

### Password Ratings (`coach.py`)
![Coach Ratings](coach-ratings.png)

### Automated Checks Passed (`check.py` — 15/15)
![Automated Checks Passed](check-passed.png)
