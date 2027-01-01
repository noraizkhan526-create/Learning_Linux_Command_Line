# Learning the Linux Command Line

This repository documents my learning journey through **The Linux Command Line** by William Shotts. I am building a practical understanding of Linux fundamentals, shell commands, file management, and system administration.

> **Goal:** Become confident using the Linux command line for everyday development and system tasks.

## Table of Contents

- [About the Project](#about-the-project)
- [Learning Progress](#learning-progress)
- [Day-by-Day Notes](#day-by-day-notes)
- [Useful Commands](#useful-commands)
- [Resources](#resources)

## About the Project

Linux is an open-source operating system built from a combination of the Linux kernel and software largely developed for the GNU project. Richard Stallman advocated calling the complete operating system "GNU/Linux," while many people commonly use "Linux." The Linux kernel is the core that starts the system and provides access to the hardware and operating system resources.

This repository follows the book's structure and records:

- Key concepts and definitions
- Commands as they are learned
- Short summaries of each chapter
- Personal observations and practice notes

## Learning Progress

| Status | Section | Topics |
| :-- | :-- | :-- |
| Completed | Day 00 | Linux, GNU, Richard Stallman, and the Linux community |
| Completed | Day 01 / Chapter 1 | The shell, basic commands, and virtual terminals |
| In progress | Exploring the system | Files, directories, and system navigation |

## Day-by-Day Notes

### Day 00: Introduction

The introduction explains Linux's history and the ideas behind free and open-source software.

- Richard Stallman began the GNU Project and contributed to free software, including the GNU C Compiler (`gcc`).
- The Linux kernel and GNU software are combined to create a complete operating system.
- Linux development includes many projects and contributors beyond GNU.
- The book is Linux-focused and is divided into four main parts.

### Day 01: Chapter 1

#### The Shell

A **shell** is a command-line interface that receives commands and communicates them to the operating system. One of the most common Linux shells is Bash, short for **Bourne Again Shell**, a successor to the original Unix `sh` shell.

The shell provides direct access to the operating system and greater control through text-based commands.

#### Essential Commands

| Command | Purpose |
| :-- | :-- |
| `pwd` | Print the current working directory |
| `ls` | List files and directories |
| `cd` | Change the current directory |
| `clear` | Clear the terminal display |
| `history` | Show previously entered commands |
| `exit` | Close the current shell session |

#### Virtual Terminals

Many Linux systems run several virtual terminals behind the graphical desktop. These text consoles can be useful for logging in, troubleshooting, or recovering a system.

| Key sequence | Action |
| :-- | :-- |
| `Ctrl + Alt + F1` through `F6` | Open virtual console terminals |
| `Alt + F1` through `F6` | Switch between virtual consoles |
| `Alt + F7` | Return to the graphical desktop |

Key combinations can vary depending on the distribution and desktop environment.

## Useful Commands

```bash
# Display the current working directory
pwd

# List files and directories
ls

# Change to another directory
cd /path/to/directory

# Display the disk space available on the filesystem
df

# Show how long the system has been running
uptime

# Display memory usage
free

# Close the current shell
exit
```

## Resources

- **Book:** [The Linux Command Line](https://linuxcommand.org/tlcl.php), by William Shotts
- **Official Linux Command Line resources:** [linuxcommand.org](https://linuxcommand.org/)
