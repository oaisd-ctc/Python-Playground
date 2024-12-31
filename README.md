# Python Playground

This repository is designed for running simple Python scripts. Each script is self-contained and can be executed directly from the command line.

## Prerequisites

Ensure you have the following installed:

- Python (version 3.11 or later)

To verify, run:

```bash
python --version
```

or

```bash
python3 --version
```

## How to Run a Script

1. Open your terminal or command prompt.
2. Navigate to the directory where this repository is located.
3. Use the following command to run a script:

```bash
python <name_of_your_file.py>
```

For example, to run a script named `main.py`, use:

```bash
python main.py
```

If your system requires `python3` instead of `python`, use:

```bash
python3 <name_of_your_file.py>
```

## Notes

- Ensure you have the required permissions to execute the script.
- If any script has dependencies, they will be specified within the script or in a `requirements.txt` file. Use the following command to install dependencies:

```bash
pip install -r requirements.txt
