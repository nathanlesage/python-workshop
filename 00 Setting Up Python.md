# Setting Up Python

In this document, you will find instructions on how to set up Python properly on all the major operating systems.

## Windows (10 or newer)

Windows is the only operating system that does not come with Python pre-installed. The easiest way to install Python is to install the “Python install manager.” At the time of writing (December 2, 2026), the most recent version is 26.4. You will always find the most recent version of the Python install manager on this page: <https://www.python.org/downloads/windows/>.

It is recommended that you install it from the Microsoft store: <https://apps.microsoft.com/detail/9NQ7512CXL7T>

You can also install it with `winget` (if you use it), by running `winget install 9NQ7512CXL7T`.

The full documentation for the Python install manager can be found here: <https://docs.python.org/3/using/windows.html>. It includes some troubleshooting steps where necessary.

After the Python install manager has been installed, you can start Python from any command prompt or PowerShell by typing `python` and pressing Enter.

## macOS

macOS includes Python by default, so you will not have to install something. To start Python, open a Terminal and type `python3`. Confirm with Enter.

## Installing Python with `homebrew`

While not necessary, it is recommended to install Python separately. This way you get control over what Python version you actually run on your computer. You cannot change the Python version of macOS itself.

To install Python, I recommend using `homebrew`. This is a tool which works like a package manager, and it is very useful for installing all kinds of software beyond Python.

First, install Homebrew by visiting <https://brew.sh/> and run the provided command in the terminal (click the Copy button to the right of the command):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

This will install Homebrew on your system. Once this is done, simply run `brew install python` to install python. Then, you can type `python3` in a terminal to start it. You can update Homebrew by running `brew upgrade` from time to time, which will update Homebrew, and any packages you have installed.

## Linux

On Linux, like with macOS, Python is available by default. Here, you won’t have to install anything, and it is recommended to just roll with whatever Python version your computer ships with. You should be able to start Python by typing `python3` (possibly just `python`, depending on the distribution) in a terminal and pressing Enter.