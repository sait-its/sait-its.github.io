## Scripting

### Reliable and Secure Scripting

---

### Topics 

- Handling runtime errors cleanly with **Python exceptions**
- Recording useful diagnostics with Python's **`logging` module**
- Protecting files with **input validation, script safety, and exit codes**
- Managing credentials safely with **environment variables and log redaction**
- Verifying fixes iteratively with **automated testing**

---

### Syntax Errors vs. Runtime Exceptions

- **Syntax Errors:** Mistakes in Python grammar (e.g., missing colon or extra parenthesis). Caught before the script even starts running.
- **Runtime Errors (Exceptions):** Valid syntax that fails *while* running (e.g., missing file, corrupt JSON, dividing by zero).

```shell
Traceback (most recent call last):
  File "report_runner.py", line 14, in load_config
    return json.loads(config_path.read_text(encoding="utf-8"))
FileNotFoundError: [Errno 2] No such file or directory: 'missing.json'
```

- Always read tracebacks **from the bottom up**: the last line tells you the exact exception type and reason.

---

### Common Automation Exceptions

<table>
  <thead>
    <tr>
      <th>Exception</th>
      <th>Typical Cause in IT Scripts</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.75em;">
    <tr>
      <td>FileNotFoundError</td>
      <td>Config file, input folder, or target file does not exist</td>
    </tr>
    <tr>
      <td>PermissionError</td>
      <td>Regular user cannot read a file or write to an output folder</td>
    </tr>
    <tr>
      <td>OSError</td>
      <td>General filesystem or I/O error (parent of FileNotFoundError &amp; PermissionError)</td>
    </tr>
    <tr>
      <td>json.JSONDecodeError</td>
      <td>Malformed or broken JSON syntax in a configuration file</td>
    </tr>
    <tr>
      <td>ValueError</td>
      <td>Invalid value conversion (e.g., int("ten"))</td>
    </tr>
    <tr>
      <td>KeyError</td>
      <td>Looking up a missing key in a dictionary</td>
    </tr>
  </tbody>
</table>

[Python Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)

---

### Handling Exceptions with `try-except`

- Wrap risky operations in **`try`**, and define how your script recovers cleanly inside **`except`**:

```python
try:
    num = int(input("Enter max files: "))
    print(100 / num)
except ValueError:
    print("Invalid input: please enter a whole number.")
except ZeroDivisionError:
    print("Value cannot be zero.")
```

---

### Handling Exceptions with `try-except`

![try_except](./reliable-and-secure-scripting.assets/try_except.webp)

---

### Catching Specific Exceptions

- In automation scripts, catch the exact exceptions you expect and capture the error details:

```python
import json
import logging
from pathlib import Path

def load_config(config_path: Path) -> dict | None:
    try:
        return json.loads(config_path.read_text(encoding="utf-8"))
    except FileNotFoundError:
        logging.error("Config file not found: %s", config_path)
    except json.JSONDecodeError as exc:
        logging.error("Invalid JSON in %s: %s", config_path, exc)
    except OSError as exc:
        logging.error("Could not read %s: %s", config_path, exc)
    return None
```

---

### The Bare `except: pass` Antipattern

- Never write a bare `except:` that silently swallows errors:

```python
# DANGEROUS: Hides missing files, typos, and corrupt JSON!
try:
    return json.loads(config_path.read_text(encoding="utf-8"))
except:
    pass
return {}
```

- **Why this breaks automation:**
  - Hides the real root cause from administrators and logs.
  - Lets the script keep running with empty or broken data.
  - Can even swallow `Ctrl+C` (`KeyboardInterrupt`).

[The Most Diabolical Python Antipattern](https://realpython.com/the-most-diabolical-python-antipattern/)

---

### Using `else` and `finally`

- **`else`:** Runs *only* if the `try` block succeeded with no exceptions.
- **`finally`:** *Always* runs (whether an error occurred or not), useful for cleanup tasks.

```python
try:
    result = 100 / count
except ZeroDivisionError:
    logging.error("Count cannot be zero.")
else:
    logging.info("Calculation succeeded: %s", result)
finally:
    logging.info("Cleanup complete.")
```

---

### Using `else` and `finally`

![try_except_else_finally](./reliable-and-secure-scripting.assets/try_except_else_finally.webp)

---

### Validation vs. Exceptions (LBYL vs. EAFP)

- Two complementary Python safety habits:
  - **LBYL (Look Before You Leap):** Check predictable conditions *before* taking action (ideal for config validation and preventing overwrites with `if report_path.exists():`).
  - **EAFP (Easier to Ask Forgiveness than Permission):** Attempt an I/O operation inside `try / except OSError` to handle unexpected runtime failures (such as a sudden disk or permission error).
- Reliable IT scripts use **both**: validate upfront, and guard file I/O with `try / except`.

---

### Why Logging Beats `print()`

- `print()` works for quick experiments, but Python's built-in **`logging`** module is built for real automation:
  - **Severity levels:** Separate routine `INFO` updates from `WARNING` and `ERROR` alerts.
  - **Automatic timestamps:** Every entry records *when* the event occurred.
  - **Multiple destinations:** Send the exact same message to the **console** and a persistent **`.log` file** at the same time.
  - **Better troubleshooting:** Keeps a permanent audit trail for unattended runs.

---

### Logging Severity Levels

- By default, Python only displays `WARNING` and higher until you configure `level=logging.INFO` (or `DEBUG`).

<table>
  <thead>
    <tr>
      <th>Level</th>
      <th>When to Use It</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.8em;">
    <tr>
      <td>DEBUG</td>
      <td>Detailed step-by-step troubleshooting info (developers only)</td>
    </tr>
    <tr>
      <td>INFO</td>
      <td>Normal operational milestones (e.g., "Report created successfully.")</td>
    </tr>
    <tr>
      <td>WARNING</td>
      <td>Something unexpected happened, but the script can continue (Python's default)</td>
    </tr>
    <tr>
      <td>ERROR</td>
      <td>A serious problem prevented an operation from completing</td>
    </tr>
    <tr>
      <td>CRITICAL</td>
      <td>Severe failure forcing the entire program to stop</td>
    </tr>
  </tbody>
</table>

---

### Configuring Logging with `basicConfig()`

- Configure logging once at the top of your script to write timestamped messages to **both** a log file and stdout:

```python
import logging
import sys
from pathlib import Path

LOG_FILE = Path("logs/runner.log")
LOG_FILE.parent.mkdir(parents=True, exist_ok=True)

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
    handlers=[
        logging.FileHandler(LOG_FILE, encoding="utf-8"),
        logging.StreamHandler(sys.stdout),
    ],
)
```

---

### Writing Clear Log Messages

- Include helpful context (which file, which setting, what failed) using `%s` placeholders:

```
logging.info("API token loaded from environment (value redacted).")
logging.error("Invalid max_files value: must be an integer from 1 to 100.")
logging.info("Report created successfully: %s", report_path)
```

```
2026-11-29 09:15:02,114 INFO API token loaded from environment (value redacted).
2026-11-29 09:15:02,115 ERROR Invalid max_files value: must be an integer from 1 to 100.
```

---

### What NOT to Put in Your Logs

- Logs are often shared with support teams, monitoring tools, or teammates.
- **Never log sensitive data:**
  - Do **not** dump an entire raw `config` dictionary if it contains credentials.
  - Do **not** print API keys, tokens, or passwords in `INFO` or `ERROR` messages.
- Log *status*, not *secrets*:
  - Bad: `logging.info("Using token: %s", api_token)`
  - Good: `logging.info("API token loaded from environment (value redacted).")`

---

### Script Safety - Validate Gate

- A fragile script starts creating folders or writing files *before* validating all inputs, leaving partial junk behind on failure.
- Follow the **Validation Gate** workflow:
  1. Load environment & configuration.
  2. **Validate every requirement first.**
  3. Only if all checks pass, execute file processing.
  4. Report the honest outcome and exit code.

---

### Script Safety - Validate Gate

![validation-gate](./reliable-and-secure-scripting.assets/validation-gate.webp)

---

### Validating Paths and Filenames Safely

- Always verify directory paths and defend against **path traversal** (such as `"../escape.csv"`):

```python
# 1. Verify directory exists
if not isinstance(raw_in, str) or not raw_in.strip():
    return False
input_dir = BASE_DIR / raw_in
if not input_dir.is_dir():
    logging.error("input_dir does not exist: %s", input_dir)
# 2. Verify report_name is a simple .csv filename (no slashes or ../)
if (
    not isinstance(report_name, str)
    or not report_name.endswith(".csv")
    or Path(report_name).name != report_name
    or "/" in report_name
    or "\\" in report_name
):
    logging.error("Invalid report_name: %s", report_name)
```

---

### Validating Numbers and Types in JSON

- JSON values can be strings (`"ten"`), Booleans (`true`), floats (`3.5`), or out-of-range integers (`0`, `-5`).
- **Python Gotcha:** In Python, `bool` is a subclass of `int`, so `isinstance(True, int)` returns **`True`**!
- Check numeric bounds safely:

```python
max_files = config.get("max_files")

if (
    not isinstance(max_files, int)
    or isinstance(max_files, bool)
    or not (1 <= max_files <= 100)
):
    logging.error("max_files must be an integer from 1 to 100.")
```

---

### Preflight Limits & Non-Overwrite Safety

- **Preflight limit check:** Count matching `.txt` files *before* creating a report; reject the run if the count exceeds `max_files`:

```python
txt_files = [p for p in input_dir.iterdir() if p.is_file() and p.suffix == ".txt"]
if len(txt_files) > max_files:
    logging.error("Found %s files, exceeding max_files (%s).", len(txt_files), max_files)
    return 2
```

- **Non-overwrite check:** Opening an existing file with `"w"` silently wipes it out! Always guard first:

```python
if report_path.exists():
    logging.error("Report already exists; refusing to overwrite: %s", report_path)
    return 2
```

---

### Designing Honest Exit Codes

- Never return `0` after an error! Automated schedulers and test suites depend on exit codes to know what happened:

- Distinguishing `1` from `2` immediately tells an admin whether the problem was **bad inputs** (`2`) or a **runtime I/O failure** (`1`).

<table>
  <thead>
    <tr>
      <th>Exit Code</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody style="font-size: 0.75em;">
    <tr>
      <td>0</td>
      <td>Report completed successfully</td>
    </tr>
    <tr>
      <td>1</td>
      <td>Runtime/processing failure after validation passed (e.g., OSError during read/write)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Bad CLI usage, missing token, missing/corrupt config, validation error, or existing output file</td>
    </tr>
  </tbody>
</table>

---

### Returning Exit Codes Cleanly in Python

- Structure your script around `main() -> int` and pass its return value directly to `sys.exit()`:

```python
def main() -> int:
    if len(sys.argv) != 2:
        logging.error("Usage: python report_runner.py <config.json>")
        return 2
    ...
    try:
        generate_report(input_dir, report_path)
    except OSError as exc:
        logging.error("Processing failed: %s", exc)
        return 1

    logging.info("Report created successfully: %s", report_path)
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

---

### Hardcoded Secrets Are Dangerous

```python
# NEVER DO THIS!
API_TOKEN = "SUPER-SECRET-OPENAI-API-TOKEN-DO-NOT-LET-ANYONE-SEE-IT"
```

- **What goes wrong:**
  - Anyone who reads the script sees the secret.
  - Once committed to **Git / GitHub**, the secret stays in commit history forever, even if you delete it in a later commit.
  - Automated bots scan public GitHub repositories for leaked keys within seconds.
- **Rule:** Keep secrets completely out of source code and out of Git repositories.

---

### What Are Environment Variables?

- **Environment variables** are key-value pairs stored in the operating system shell and passed into your script at runtime.
- They keep sensitive values (API tokens, database passwords) **separate from your code and JSON config files**.

![linux-env-var](./reliable-and-secure-scripting.assets/linux-env-var.webp)

---

### Reading Environment Variables in Python

- Use **`os.getenv("VAR_NAME", "")`** to read an environment variable safely without crashing if it is missing:

```python
import logging
import os

api_token = os.getenv("REPORT_API_TOKEN", "").strip()

if not api_token:
    logging.error("Missing required environment variable: REPORT_API_TOKEN")
    return 2

logging.info("API token loaded from environment (value redacted).")
```

- Always `.strip()` whitespace and reject empty or missing tokens before doing any work.

---

### Setting Environment Variables in Terminal

- Pass a secret temporarily for a single run (or current terminal session) without saving it to any file:

```bash
# Linux / macOS (Bash) - applies to this single command only
REPORT_API_TOKEN="DEMO-TOKEN-123" python3 report_runner.py config.json
echo $?
```

```powershell
# Windows PowerShell - applies to the current terminal session
$env:REPORT_API_TOKEN = "DEMO-TOKEN-123"
python report_runner.py config.json
$LASTEXITCODE
```

---

### Secret Hygiene Checklist

- **Never hardcode** passwords, API keys, or tokens inside `.py`, `.sh`, or `.ps1` files.
- **Never commit** real secrets or `.env` files to Git (add `.env` to `.gitignore`).
- **Always redact** secrets from console output, error messages, and log files.
- **Use fictional placeholder values** (`DEMO-TOKEN-123`) in lab exercises and tests.
- In production, organizations use dedicated secret managers (Azure Key Vault, AWS Secrets Manager, HashiCorp Vault).

---

### Why Automate Script Testing?

- Manually running 6 or 7 test cases every time you edit a script is slow, tedious, and easy to forget.
- **Automated testing** runs a repeatable suite of checks in under a second to verify:
  - Normal ("happy path") behavior works accurately.
  - Invalid inputs, missing files, and edge cases fail safely with the expected exit codes.
  - Fixing one bug did not accidentally break something else (**regressions**).

---

### What is Unit Testing?

- A **unit** is a small, testable piece of code (such as a function or a CLI command).
- Python includes **`unittest`** in its standard library (no install required):
  - Subclass `unittest.TestCase`.
  - Name test methods starting with **`test_`**.
  - Use assertions (`assertEqual`, `assertTrue`, `assertFalse`, `assertRaises`) to verify expected outcomes.

[Python `unittest` Documentation](https://docs.python.org/3/library/unittest.html)

---

### Simple `unittest` Example

```python
import unittest

def is_valid_limit(value) -> bool:
    return isinstance(value, int) and not isinstance(value, bool) and 1 <= value <= 100

class TestValidation(unittest.TestCase):
    def test_valid_limits(self):
        self.assertTrue(is_valid_limit(1))
        self.assertTrue(is_valid_limit(100))

    def test_invalid_limits(self):
        self.assertFalse(is_valid_limit(0))
        self.assertFalse(is_valid_limit("ten"))
        self.assertFalse(is_valid_limit(True))

if __name__ == "__main__":
    unittest.main()
```

---

### The Red-Green-Refactor Loop

- **Test-Driven Development (TDD)** follows a fast, three-step cycle:
  1. **Red:** Run an automated test and watch it fail (confirming the bug or missing feature).
  2. **Green:** Write just enough clean code to make the test pass.
  3. **Refactor:** Improve code clarity and re-run all tests to ensure nothing broke.

---

### Test-Driven Development Mindset

![fowler-tdd](./reliable-and-secure-scripting.assets/fowler-tdd.png)

---

### Testing in the Age of AI Coding

- **You are responsible for the quality and safety of your script**, whether you wrote it by hand or with an AI assistant.
- AI-generated scripts frequently contain subtle reliability flaws (such as swallowing errors, skipping edge cases, or printing debug secrets).
- Running an **automated test suite** gives you fast, objective proof that your code actually meets every requirement.

---

### Key Takeaways

- Catch **specific exceptions** (`FileNotFoundError`, `json.JSONDecodeError`, `OSError`) and never use bare `except: pass`.
- Use Python's **`logging`** module to capture timestamped `INFO` and `ERROR` records without leaking secrets.
- Follow **"check everything before changing anything"**: validate paths, filenames, ranges, limits, and non-overwrite checks before writing output.
- Load secrets from **environment variables (`os.getenv`)** instead of hardcoding them in scripts or config files.
- Return **honest exit codes (`0`, `1`, `2`)** and verify every fix with **automated tests**.

---

### Sources:

- https://docs.python.org/3/tutorial/errors.html
- https://realpython.com/python-exceptions/
- https://realpython.com/the-most-diabolical-python-antipattern/
- https://docs.python.org/3/howto/logging.html
- https://realpython.com/python-logging/
- https://docs.python.org/3/library/os.html#os.getenv
- https://docs.python.org/3/library/unittest.html
- https://martinfowler.com/bliki/TestDrivenDevelopment.html