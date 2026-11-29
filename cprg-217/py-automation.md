## Scripting

### Python Automation

---

### Topics

- Automating file and directory operations with **pathlib**
- Building reusable CLI tools with **argparse**
- Validating user inputs and failing gracefully with exit codes
- Fingerprinting files using **hashlib**
- Organizing and grouping data with **lists and dictionaries**

---

### Why Automate File Operations with Python?

- IT staff regularly inspect large folders of logs, backups, exports, and configuration files.
- Manually opening files to compare contents or verify folder structure is slow and error-prone.
- Python's **Standard Library** includes everything needed for file automation (`pathlib`, `argparse`, `hashlib`, `sys`) with **no third-party packages required**.

---

### File I/O: The `with open()` Pattern

- Python's built-in `open()` function reads or writes files; wrapping it in a **`with`** block ensures the file closes automatically when finished:
  ```python
  # Reading a text file safely
  with open("notes.txt", "r", encoding="utf-8") as file:
      content = file.read()
      print(content)
  ```

- Common file modes:
  - `"r"` : read text (default)
  - `"w"` : write text (overwrites existing file)
  - `"a"` : append text to the end of a file
  - `"rb"` : read raw binary bytes

---

### Text Mode vs. Binary Mode (Raw Bytes)

- **Text mode (`"r"`):** Decodes file contents into Python strings (`str`). Fails on non-text files like images, ZIP archives, or binaries.
- **Binary mode (`"rb"`):** Reads exact raw **`bytes`** without trying to decode characters.
- When calculating file hashes or comparing exact contents, **raw bytes work on every file type** (`.txt`, `.csv`, `.json`, `.png`, `.pdf`).

```python
with open("settings.json", "rb") as file:
    raw_data = file.read()
    print(type(raw_data))    # <class 'bytes'>
```

[Reading Binary Files in Python](https://www.pythonmorsels.com/reading-binary-files-in-python/)

---

### Introducing `pathlib`

- Different operating systems use different path separators (`/` on Linux/macOS vs. `\` on Windows).
- Python's **`pathlib.Path`** treats filesystem paths as **objects** instead of fragile strings:
  - Builds cross-platform paths automatically using the `/` operator.
  - Provides clean built-in methods for inspecting, validating, and reading files.

---

### Creating and Inspecting `Path` Objects

```python
from pathlib import Path

file_path = Path("evidence") / "settings.json"

print(file_path)           # evidence/settings.json (or evidence\settings.json)
print(file_path.name)      # settings.json
print(file_path.stem)      # settings
print(file_path.suffix)    # .json
print(file_path.parent)    # evidence
```

[Python's pathlib Module: Taming the File System](https://realpython.com/python-pathlib/)

---

### Checking Paths Before Using Them

- Never assume a user-supplied path exists or points to the right kind of item!
- `Path` objects give you simple Boolean checks:

```python
from pathlib import Path

target = Path("evidence")

print(target.exists())     # True if file or directory exists
print(target.is_dir())     # True if target is a directory
print(target.is_file())    # True if target is a regular file
```

- Checking `.exists()` and `.is_dir()` prevents unhandled crashes before your script touches the filesystem.

---

### Quick File Reading with `pathlib`

- For small and medium files, `Path` provides concise helper methods that open, read, and close the file automatically:

```python
from pathlib import Path

doc = Path("evidence/helpdesk_notes.txt")

# Read as decoded text (str)
text = doc.read_text(encoding="utf-8")

# Read as raw bytes (ideal for hashing any file type)
raw_bytes = doc.read_bytes()
```

- Remember: `read_bytes()` reads the exact binary data, so you do not need to parse `.csv` or `.json` files just to fingerprint them.

---

### Listing Files in a Directory

- **`folder.iterdir()`** iterates over everything inside a directory (it does **not** search subfolders recursively).
- Two important habits when calling `iterdir()`:
  1. Wrap it in **`sorted(...)`** so results always print in predictable alphabetical order.
  2. Check **`if item.is_file():`** so subdirectories are skipped cleanly.

```python
from pathlib import Path

folder = Path("evidence")
for item in sorted(folder.iterdir()):
    if item.is_file():
        print(item.name)
```

[How to Get a List of All Files in a Directory With Python](https://realpython.com/get-all-files-in-directory-python/)

---

### Directory Inspection Example

- Combine `iterdir()`, `is_file()`, and `.stat().st_size` to inspect all direct files in a folder:

```python
from pathlib import Path

folder = Path("evidence")

for file_path in sorted(folder.iterdir()):
    if file_path.is_file():
        size = file_path.stat().st_size
        print(f"{file_path.name:25} {size} bytes")
```

---

### Why Build Command-Line Interfaces?

- Hardcoding a folder name inside your script forces you to edit the code every time you inspect a new directory.
- Accepting **command-line arguments** turns a one-off script into a reusable IT tool:

```bash
python file_detective.py evidence hash
python file_detective.py evidence hash --dedupe
```

- Positional arguments tell the tool **what** to act on; optional flags control **how** it behaves.

---

### Introducing `argparse`

- Python's standard **`argparse`** module handles CLI parsing for you:
  - Reads positional arguments and optional flags (`--flag`).
  - Converts argument types automatically (e.g., `type=Path`, `type=int`).
  - Restricts allowed values using `choices=[...]`.
  - Automatically generates **`-h` / `--help`** usage documentation.

[Official Python Argparse Tutorial](https://docs.python.org/3/howto/argparse.html)

---

### Positional Arguments in `argparse`

- Positional arguments are **required** and matched by order on the command line:

```python
import argparse
from pathlib import Path

parser = argparse.ArgumentParser(description="Inspect files in a folder.")
parser.add_argument("folder", type=Path)
parser.add_argument("action", choices=["hash"])

args = parser.parse_args()
print(type(args.folder))   # <class 'pathlib.PosixPath'> or WindowsPath
print(args.action)         # hash
```

- `type=Path` automatically converts the incoming string into a `Path` object!
- `choices=["hash"]` rejects any unsupported action with a clean usage error.

---

### Optional Flags (`action="store_true"`)

- Optional flags start with `--` (or `-`) and are not required.
- Setting **`action="store_true"`** creates a **Boolean switch**:
  - Flag omitted → `False`
  - Flag included → `True`

```python
parser.add_argument("--dedupe", action="store_true", help="Show duplicate files only")
args = parser.parse_args()

if args.dedupe:
    print("Duplicate detection enabled.")
```

---

### Complete `argparse` Example

- The following code builds a CLI argument parser. It takes positional arguments and a optional flag:

```python
import argparse
from pathlib import Path

parser = argparse.ArgumentParser(description="Folder inspection CLI.")
parser.add_argument("folder", type=Path, help="Folder to inspect")
parser.add_argument("action", choices=["hash"], help="Action to run")
parser.add_argument("--dedupe", action="store_true", help="Show duplicates only")
args = parser.parse_args()
```

```bash
python tool.py --help
# usage: tool.py [-h] [--dedupe] folder {hash}
```

- More examples: [Real Python argparse Guide](https://realpython.com/command-line-interfaces-python-argparse/) | [argparse_example.py](https://github.com/sait-its/awesome-cprg-217/blob/main/unit-01/argparse_example.py)

---

### Why Input Validation Matters

- What happens if a user runs your script with bad inputs?
  ```
  # Nonexistent folder -> crashes with FileNotFoundError traceback!
  python file_detective.py missing_folder hash
  
  # File instead of folder -> crashes with NotADirectoryError traceback!
  python file_detective.py evidence/settings.json hash
  ```

- Unhandled Python tracebacks confuse users and hide what went wrong.
- Good automation tools **validate inputs first** and fail cleanly with clear messages.

---

### Validating Folder Paths Cleanly

- Always validate the path **before** calling `args.folder.iterdir()`:

```python
if not args.folder.exists():
    parser.error(f"Folder does not exist: {args.folder}")

if not args.folder.is_dir():
    parser.error(f"Expected a folder, but received a file: {args.folder}")
```

![validate-before-iter](./py-automation.assets/validate-before-iter.webp)

---

### Failing Gracefully

- Both options stop the script cleanly with **no Python traceback** and a **nonzero exit code**:

```python
# Option 1: argparse helper (prints usage + error message, exits with code 2)
parser.error(f"Folder does not exist: {args.folder}")

# Option 2: sys.exit() with an error message (prints to stderr, exits with code 1)
import sys
sys.exit(f"Error: Folder does not exist: {args.folder}")
```

- Avoid plain `print("Error")` followed by `return` (which still exits with `0`, falsely signaling success!).

---

### Exit Codes in Automation

- Every command-line program returns a numeric **exit status** to the operating system:
  - **`0`** : Command completed successfully.
  - **Nonzero (`1`, `2`, etc.)** : An error occurred.
- Check the last command's exit code immediately in your terminal:

```bash
# Linux / macOS (Bash)
echo $?

# Windows PowerShell
$LASTEXITCODE
```

---

### What is Hashing (File Fingerprinting)?

- A **hash function** takes any amount of input bytes and computes a fixed-length digital fingerprint called a **hash** or **digest**.
- Instead of manually comparing files line-by-line, you compare their short hash strings.

![hash-function](./py-automation.assets/hash-function.png)

---

### Key Properties of File Hashes

- **Deterministic:** Identical file contents *always* produce the exact same hash.
- **Filename-independent:** Renaming or copying a file does **not** change its content hash. Two files with different names and identical bytes have the **exact same hash**.
- **Avalanche effect:** Changing even **one single character** (or space) inside a file produces a completely different hash.

```text
"Hello World"  ->  b10a8db164e0754105b7a99be72e3fe5
"Hello world"  ->  3e25960a79dbc69b674cd4ec67a72c62
```

[What Is Hashing, and How Does It Work?](https://www.codecademy.com/resources/blog/what-is-hashing/)

---

### Using `hashlib` in Python

- Python's built-in **`hashlib`** module supports standard algorithms like MD5 and SHA-256:

```python
import hashlib
from pathlib import Path

file_path = Path("evidence/helpdesk_notes.txt")
raw_bytes = file_path.read_bytes()

# Calculate MD5 and format as a readable hexadecimal string
digest = hashlib.md5(raw_bytes).hexdigest()
print(digest)
# Example: de7c6c2a2ff9a2a460cdd33a92f09512
```

- **`.hexdigest()`** converts raw binary digest bytes into a lowercase hexadecimal string (32 characters for MD5, 64 characters for SHA-256).

---

### Hashing Files in a Folder

```python
import hashlib
from pathlib import Path

folder = Path("evidence")

for file_path in sorted(folder.iterdir()):
    if file_path.is_file():
        digest = hashlib.md5(file_path.read_bytes()).hexdigest()
        print(f"{file_path.name} {digest}")
```

```text
helpdesk_notes.txt de7c6c2a2ff9a2a460cdd33a92f09512
network_notes.txt  56e68b5ef31940a1b001548c517755ad
notes_backup.txt   de7c6c2a2ff9a2a460cdd33a92f09512
```

---

### MD5 vs. SHA-256

- **MD5** is fast and convenient for learning file fingerprinting and spotting duplicate candidates.
- However, **MD5 is NOT cryptographically secure** (researchers can intentionally craft two different files with the same MD5 hash, known as a *collision*).
- **Best Practice in Production:**
  - Use **`hashlib.sha256()`** for security and integrity checks.
  - Treat matching hashes as **duplicate candidates** and verify before deleting anything.

[`hashlib` Official Documentation](https://docs.python.org/3/library/hashlib.html)

---

### Lists

- A **list (`[]`)** stores an ordered sequence of items (such as filenames sharing a hash):

```python
matching_files = []
matching_files.append("helpdesk_notes.txt")
matching_files.append("notes_backup.txt")

print(len(matching_files))    # 2
for name in matching_files:
    print(f"  {name}")
```

- Checking `len(matching_files) > 1` tells you immediately whether a group contains duplicates!

---

### Dictionaries

- A **dictionary (`{}`)** maps unique keys to values.
- To group duplicate files cleanly, use a **dictionary of lists**:
  - **Key:** the MD5 hash string
  - **Value:** a list of filenames that produced that hash

![python-dict](./py-automation.assets/python-dict.png)

Credit: [Stanford - Python Dict](https://cs.stanford.edu/people/nick/py/python-dict.html)

---

### Grouping Matching Hashes

- Calculate each file's hash **once** and store its filename under that hash key:
  ```python
  hash_groups = {}
  
  for file_path in sorted(folder.iterdir()):
      if file_path.is_file():
          digest = hashlib.md5(file_path.read_bytes()).hexdigest()
  
          if digest not in hash_groups:
              hash_groups[digest] = []
          hash_groups[digest].append(file_path.name)
  ```

- Shorthand alternative using `.setdefault()`:
  ```python
  hash_groups.setdefault(digest, []).append(file_path.name)
  ```

---

### Filtering for Duplicate Groups

- Loop through `hash_groups.items()` and print **only** groups with **more than one filename**:

```python
found_duplicates = False

for digest, names in hash_groups.items():
    if len(names) > 1:
        found_duplicates = True
        print(f"Duplicate files ({digest}):")
        for name in names:
            print(f"  {name}")

if not found_duplicates:
    print("No duplicate files found.")
```

---

### Key Takeaways

- Use **`pathlib.Path`** (`iterdir()`, `is_file()`, `exists()`, `is_dir()`, `read_bytes()`) for clean, cross-platform file automation.
- Use **`argparse`** (`type=Path`, `choices`, `action="store_true"`) to build reusable CLI tools.
- Validate paths early and exit cleanly with **`parser.error()`** or **`sys.exit()`** so users never see raw tracebacks.

---

### Key Takeaways

- Hash raw file bytes with **`hashlib`** to detect identical content regardless of filename, remembering MD5 is for fingerprinting practice rather than security.
- Group matching hashes using a **dictionary of lists** and filter for `len(names) > 1` to report duplicate candidates safely.

---

### Sources:

- https://docs.python.org/3/howto/argparse.html
- [Command-Line Interfaces With Python's argparse](https://realpython.com/command-line-interfaces-python-argparse/)
- https://realpython.com/python-pathlib/
- https://realpython.com/get-all-files-in-directory-python/
- [Reading binary files in Python](https://www.pythonmorsels.com/reading-binary-files-in-python/)
- https://docs.python.org/3/library/hashlib.html
- [What Is Hashing, and How Does It Work?](https://www.codecademy.com/resources/blog/what-is-hashing/)