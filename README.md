# Linux Fundamentals & Environment Setup - Day 1

## 📌 Overview
This document contains personal notes and configurations for basic Linux system administration, package management (APT), and secure file system navigation.

## 🛠️ Environment Configuration (.bashrc Aliases)
To optimize the terminal workflow and increase efficiency, the following custom aliases were added to the `.bashrc` file:
* `alias py="python3"` : Launches the Python 3 environment quickly.
* `alias update="sudo apt update && sudo apt upgrade"` : Updates and upgrades system packages in a single command.
* `alias ll="ls -la"` : Displays a detailed list of all files, including hidden ones, ownership, and permissions.
* `alias c="clear"` : Clears the terminal screen instantly.
* `alias gs="git status"` : Checks the current status of the Git repository.

## 📦 Package Management (APT)
Installing essential tools on Debian/Ubuntu-based systems:
* `sudo apt update` : Refreshes the package repositories and checks for the latest versions.
* `sudo apt install python3 python3-pip python3-venv` : Installs Python, the package manager (pip), and the virtual environment module (venv).

## 🔐 Security & File System Operations (Practical Labs: Bandit 0-5)
Successfully demonstrated the ability to navigate standard and hidden files, handle special characters in system environments, and establish remote connections.

* **Remote Access:** 
  `ssh user@host -p port` - Establishes a secure shell connection to remote servers.
* **Handling Special Characters (Dashes):** 
  `cat ./-filename` - Prevents files starting with a dash (-) from being misinterpreted as command flags/options.
* **Handling Spaces in Filenames:** 
  `cat "file name with spaces"` - Reads files with spaces in their names using quotation marks or escape characters (\).
* **Hidden Files Exploration:** 
  `ls -a` - Lists all files, including hidden ones that start with a dot (.) and are excluded from the standard output.
* **File Type Identification:** 
  `file ./*` - Analyzes and distinguishes between human-readable text (ASCII) and binary/executable data files among unknown items.
