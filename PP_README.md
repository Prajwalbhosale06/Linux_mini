# newproject

> `newproject` creates a basic project folder with `src`, `docs`, and a starter `README.md` in one command.

**Team:** The zero'th index — Prajwal Bhosale, Param Gala  
**Repository:** Not created yet  
**Date:** 03-12-2026

---

## 1. The problem

When we start a small coding project, we repeatedly create the same folders and a README by hand. This is simple work, but it is repetitive and easy to do inconsistently.

### What we keep doing by hand

```bash
mkdir my-website
mkdir my-website/src
mkdir my-website/docs
touch my-website/README.md
echo "# my-website" > my-website/README.md
```

### Evidence that this is real

Run this on the computer where you created the project, then paste the real output below:

```bash
history | grep -E "mkdir|touch|README" | tail -20
```

```text
TODO: Paste your group’s real terminal output here.
```

We do this whenever we begin a small website, class assignment, or practice project. It costs several commands each time and makes it possible to forget a folder or README file.

### Who else has this problem

Students who begin small projects often repeat this setup. This tool is aimed at our group first, but it can also help classmates who want the same simple structure every time.

---

## 2. Prior art — what already exists

Existing tools can initialize projects, but they are often designed for one language or framework. Our need is a small, language-independent starter structure with no dependencies.

### Tools we need to try and compare

> Before submission, run each tool below and replace the TODO cells with your real results. Do not claim that a tool was tried until your group has run it.

| Tool | Where we found it | What it does | Why it may not solve our problem |
|---|---|---|---|
| `mkdir -p` | `man mkdir` | Creates folders, including nested folders. | It does not create a README or apply a full project structure in one named command. |
| `npm init` | `npm --help` | Initializes a JavaScript/Node.js project. | It is specific to Node.js and creates package metadata rather than our general `src` and `docs` structure. |
| `cookiecutter` | Python package index / documentation | Creates projects from templates. | It is more powerful, but requires Python and a template; that is unnecessary for our small Bash tool. |

### Evidence of trying them

```bash
# Run these commands, then paste the real output below.
mkdir -p prior-art-demo/src prior-art-demo/docs
npm init --yes
cookiecutter --help
```

```text
TODO: Paste real output. If cookiecutter is not installed, record that fact and the command that showed it.
```

`mkdir -p` is closest to the folder-creation part of our tool, and we will use it inside the script. It does not add the README or give the workflow a reusable command name. Framework generators such as `npm init` and `cookiecutter` are useful in their own contexts, but they add language- or template-specific setup that our assignment does not need.

### Where we searched

- [ ] `man -k mkdir`
- [ ] GitHub search for Bash project generators
- [ ] `brew search cookiecutter`
- [ ] Stack Overflow for “Bash create project structure”
- [ ] Asked a classmate: record their name and response

### The gap, in one sentence

Existing tools can create directories or initialize framework-specific projects, but none of them give us this exact minimal `src` + `docs` + `README.md` structure through one dependency-free Bash command.

---

## 3. What we are building

### In scope

- Accept a project name as one command-line argument.
- Create a project directory with `src` and `docs` subdirectories.
- Create a starter `README.md` titled with the project name.
- Print a confirmation after successfully creating the project.
- Print usage instructions and return an error if no project name is supplied.

### Out of scope

- Creating language-specific files such as `package.json`, virtual environments, or Git repositories.
- Deleting, overwriting, or cleaning existing project files.
- Supporting project templates, flags, or network downloads in the first version.

### How we will know it worked

This tool is successful if it turns five manual setup commands into one command, and our group uses it again after the assignment ends.

---

## 4. Tech stack

| Choice | What we picked | Why, and what we rejected |
|---|---|---|
| Language | Bash | Bash is installed on macOS and Linux systems and is suitable for simple filesystem automation. We rejected a larger language because the task is small. |
| Argument parsing | `$1` with an empty-value check | The tool accepts one required project name, so a full parsing library would be unnecessary. |
| Other dependencies | `mkdir`, `echo` | These standard shell commands are enough; no packages need to be installed. |
| Testing | Manual terminal checks | We can verify the created files with `ls` and `cat`. |
| Packaging / install method | Executable script | `chmod +x newproject` is simple for a classroom project. |

### Why this language

We chose Bash because the command only checks one argument and creates files and directories. Bash lets us call built-in system commands directly, so the tool stays small and easy for beginners to read. A Python or Node.js solution would work, but would require an interpreter and extra project setup for a job that Bash handles well.

### What we are deliberately not using

We are not using external packages, APIs, or a framework generator. The tool should work offline with standard command-line programs.

---

## 5. Architecture

```mermaid
flowchart TD
    A[User runs ./newproject project-name] --> B{Was a name supplied?}
    B -->|No| C[Print usage and exit 1]
    B -->|Yes| D[Create project, src, and docs directories]
    D --> E[Write README.md]
    E --> F[Print confirmation and exit 0]
```

### Components

| Part | Responsibility | File |
|---|---|---|
| Shebang | Chooses Bash to run the script | `newproject` |
| Argument check | Rejects an empty project name | `newproject` |
| Directory creation | Creates the requested folder structure | `newproject` |
| README writer | Adds a title to the project README | `newproject` |

### Data flow

The user supplies a project name such as `my-website` as `$1`. The script uses that name in directory paths, creates the folders, then writes `# my-website` to `my-website/README.md`. The only data source is the user’s command-line argument; the output is the new structure on the local filesystem.

### What happens when things go wrong

| If this happens | The tool does this |
|---|---|
| No project name is supplied | Prints `Usage: newproject <project-name>` and exits with code `1`. |
| The operating system cannot create a directory | The underlying command prints an error and the script stops without claiming success. |
| A folder with the same name already exists | `mkdir -p` keeps existing folders; the group should decide whether overwriting the README is acceptable before final submission. |

---

## 6. Usage

### Synopsis

```text
./newproject <project-name>
```

### Commands and flags

Version 1 has no flags. It accepts one required project name.

| Flag | Long form | What it does | Default |
|---|---|---|---|
| — | — | Supply the project name as the first argument. | Required |

### Examples

**Basic use**

```bash
$ ./newproject my-website
Created project: my-website
```

```bash
$ ls my-website
README.md  docs  src
```

**Check the generated README**

```bash
$ cat my-website/README.md
# my-website
```

**When it fails**

```bash
$ ./newproject
Usage: newproject <project-name>
```

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Project was created successfully. |
| 1 | No project name was supplied. |
| Other non-zero code | A system command, such as `mkdir`, failed. |

### Installation

Save the following code in a file named `newproject`:

```bash
#!/usr/bin/env bash

if [ -z "$1" ]; then
  echo "Usage: newproject <project-name>"
  exit 1
fi

mkdir -p "$1/src" "$1/docs"
echo "# $1" > "$1/README.md"

echo "Created project: $1"
```

Make it executable and run it:

```bash
chmod +x newproject
./newproject my-website
```

---

## 7. References

> Add the exact links your group reads and one sentence about how each source helped. Suggested places to begin:

- [Bash manual](https://www.gnu.org/software/bash/manual/) — use this to verify Bash syntax such as positional arguments and exit codes.
- [GNU Core Utilities: `mkdir`](https://www.gnu.org/software/coreutils/manual/html_node/mkdir-invocation.html) — use this to verify how `mkdir -p` behaves.
- [ShellCheck](https://www.shellcheck.net/) — use this to check the final script for common shell-script mistakes.
