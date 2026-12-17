# Operating Systems Introduction

**Date:** 2026-12-17
**Platform:** TryHackMe, Operating Systems Introduction
**Level:** Foundations
**Focus:** What an operating system does behind the scenes

## Summary
This room explains what an operating system (OS) really does and why it matters for security. It covers privileges, user management, memory handling and processes. In the practical exercise, I investigated a mystery computer and used the operating system to look at its hardware and file systems.

## What I learned
- **An OS manages the computer for you.** It sits between the user and the hardware, and it controls how programs use memory, storage and other resources.
- **Privileges control what a user or program is allowed to do.** Limiting privileges is a basic security protection.
- **User management** decides who can log in and what each account can access.
- **Memory handling:** the OS decides how running programs share the computer's memory.
- **Processes** are programs that are currently running. The OS starts, tracks and stops them.
- **Two ways to interact with an OS:**
  - **GUI (graphical user interface):** you interact by clicking and tapping.
  - **CLI (command-line interface):** a text-based interface where you type commands to control the system with precision and speed.

## The practical exercise
I was given a mystery computer from a friend and used the operating system to take a look at its hardware and its file systems. It showed me that an OS is the tool that lets you see what a machine contains and how it is set up.

## Key terms
| Term | My explanation |
|------|----------------|
| Operating system | Software that manages the hardware and lets programs and users work on a computer |
| Privileges | The permissions that decide what a user or program can do |
| Process | A program that is currently running |
| Memory | Where running programs keep the data they are using |
| File system | How files are organized and stored on a device |
| GUI | An interface you use by clicking and tapping |
| CLI | A text interface where you type commands |

## How this connects to a real SOC job
SOC analysts investigate activity on computers. To spot something suspicious, such as an unusual process or an account with too many privileges, they first need to know what normal looks like on Windows and Linux. This room gave me that starting point.

