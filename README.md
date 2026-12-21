# Mini-Linux-Shell

A simplified Linux command-line shell with command pipelining, built as an Operating Systems project. It runs commands, redirects input and output, and connects processes using pipes, using Linux system calls directly (no `system()`).

> **Status:** in development. The features below are the project requirements.

## Features

| Feature | Description | System calls / tools |
|---|---|---|
| Command interpreter | Parse commands and arguments | |
| Process creation | Run each command in a child process | `fork()` |
| Command execution | Execute Linux commands | `execvp()` |
| Pipelining | Send one command's output to another | `pipe()` |
| Redirection | Redirect input and output to files | `dup2()` |
| Background execution | Run commands with `&` | |
| Process synchronization | Wait for and reap child processes | `wait()`, `waitpid()` |
| Command history | Save executed commands to a text file | |
| Error handling | Report invalid commands and failed execution | |

## Example session

```text
[SYSTEM] Mini Linux Shell Started
MyShell> ls
Documents  Downloads  Pictures
MyShell> echo Hello > output.txt
MyShell> ls | wc -l
3
MyShell> sleep 10 &
[BACKGROUND] Process started. PID: 2045
MyShell> exit
[SYSTEM] Command history saved.
```

## Requirements

- Linux (or WSL on Windows)
