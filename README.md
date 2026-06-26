# Shell Scripting Practice

A collection of Bash scripts covering core shell scripting concepts, written as hands-on practice while learning Bash fundamentals for DevOps.

## What This Covers

Each script focuses on one specific concept, building up from basics to more advanced shell scripting techniques: variables, data types, conditionals, loops, functions, exit codes, terminal colors, the `set` builtin, and error handling with traps.

## Scripts

| File | Topic |
|------|-------|
| `01-variable.sh` | Declaring and using variables |
| `02-datatypes.sh` | Shell data types (strings, integers, arrays) |
| `03-conditions.sh` | `if` / `else` / `elif` conditional logic |
| `04-exitcode.sh` | Exit codes and checking command success/failure (`$?`) |
| `05-functions.sh` | Defining and calling shell functions |
| `06-loops.sh` | `for`, `while`, and `until` loops |
| `07-colors.sh` | Printing colored terminal output using ANSI escape codes |
| `08-set.sh` | Using `set` options (e.g. `set -e`, `set -x`) for script behavior and debugging |
| `09-trap.sh` | Error handling and cleanup using `trap` for signal handling |
| `sample-shell.sh` | A general-purpose sample script combining multiple concepts |


## Prerequisites

- A Bash-compatible shell (Linux, macOS, or WSL on Windows)
- No external dependencies — these are plain Bash scripts

## Usage

Make a script executable, then run it:

```bash
chmod +x 03-conditions.sh
./03-conditions.sh
```

Or run any script directly with `bash`:

```bash
bash 06-loops.sh
```

## Status

This is a personal learning/practice repo for Bash scripting fundamentals, building toward the shell automation used in the [`Shell-roboshop`](https://github.com/Naga-Sai-Prasanna/Shell-roboshop) deployment project.# shell-basic
