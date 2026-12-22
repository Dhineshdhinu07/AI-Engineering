# Terminal Commands

A quick reference for commonly used macOS/Linux terminal commands.

## File System Navigation

### `pwd` — Print the working directory

Shows the full path of the current folder.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % pwd
/Users/dhineshmohanraj/AI-Engineering
```

### `ls` — List folder contents

Shows files and folders in the current location. Use `ls -la` to include hidden items and show detailed information.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % ls
AI Engineering Roadmap 12 Weeks.pdf     foundations-checklist.md
foundations
```

### `cd <folder>` — Change directory

Moves into another folder.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % cd foundations
dhineshmohanraj@Dhineshs-MacBook-Air-2 foundations %
```

### `cd ..` — Move to the parent directory

Moves up one level.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 foundations % cd ..
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering %
```

### `cd ~` — Go to the home directory

Moves directly to the current user's home folder.

## Managing Files and Folders

### `mkdir <folder-name>` — Create a directory

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % mkdir python
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % ls
AI Engineering Roadmap 12 Weeks.pdf     foundations-checklist.md
foundations                             python
```

### `touch <file-name>` — Create a file

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % touch notes.txt
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % ls
AI Engineering Roadmap 12 Weeks.pdf     notes.txt
foundations                             python
foundations-checklist.md
```

### `cp <source> <destination>` — Copy a file

Use `cp -r <source-folder> <destination-folder>` to copy a directory.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % cp notes.txt backup.txt
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % cat notes.txt
Hello world
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % cat backup.txt
Hello world
```

### `mv <source> <destination>` — Move or rename

Moves a file to a different location or renames it.

```console
mv notes.txt backup.txt
```

### `rm <file>` — Remove a file

Permanently deletes a file and bypasses the Trash.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % rm notes.txt
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % rm backup.txt
```

### `rm -rf <folder>` — Force-remove a folder

Permanently deletes a folder and everything inside it.

> **Warning:** This command is destructive and should be used carefully.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % rm -rf python
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % ls
AI Engineering Roadmap 12 Weeks.pdf     foundations-checklist.md
foundations
```

## Viewing Content

### `cat <file>` — Print file contents

Displays the entire contents of a file in the terminal.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % cat notes.txt
Hello world
```

### `grep "<text>" <file>` — Search inside a file

Finds matching words or phrases in a file.

```console
dhineshmohanraj@Dhineshs-MacBook-Air-2 AI-Engineering % grep "python" foundations-checklist.md
- [ ] Run a `.py` file with `python file.py`
- [ ] Reading `.env` files with `python-dotenv`
```

### `clear` — Clear the screen

Clears previous command output from the terminal display.
