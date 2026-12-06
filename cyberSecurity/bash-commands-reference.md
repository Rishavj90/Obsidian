# Bash Scripting Course — Command Reference
---
## 1. Terminal & shell basics

The terminal is the window; Bash is the shell running inside it. Bash is a **REPL** (read–eval–print loop): it reads a command, evaluates it, prints output, and loops. The shell always has a **working directory** (a folder).

### `echo` (builtin)
- Prints its arguments to stdout.
- `-n` = no trailing newline; `-e` = interpret backslash escapes.
- Also exists as `/bin/echo`; behavior can differ slightly between versions.
- Example: `echo "hello $USER"` · `echo -n "wait..."` · `echo -e 'a\tb'`

### `pwd` (builtin)
- Print working directory (where the shell currently is).
- `$PWD` holds the same value.
- Example: `pwd` → `/Users/dave`

### `ls` (external)
- List directory contents.
- `-a` include hidden dotfiles · `-l` long format · `-h` human-readable sizes · `-1` one per line · `-p` append `/` to directories · `--color=auto|always|never`.
- Example: `ls -lah` · `ls -a` · `ls --color=never`

### `cd` (builtin)
- Change directory. No argument goes to `$HOME`.
- `cd -` returns to the previous directory (uses `$OLDPWD`).
- Example: `cd projects` · `cd ..` · `cd -`

### `touch` (external)
- Create an empty file, or update an existing file's timestamp.
- Example: `touch file.ext` · `touch lesson{1,2,3}.txt`

### `rm` (external) — dangerous
- Permanently deletes files; there is **no trash/recycle bin**.
- `-i` prompts for confirmation; `-r` recursive; `-f` force.
- Accepts globs, so one typo can delete many files.
- Example: `rm file.ext` · `rm -i lesson*` · `rm -r olddir`
- ⚠️ `rm *` deletes everything in the current directory.

### `clear` (external)
- Clears the visible screen (prints terminal escape codes; it does not delete history).
- `Ctrl-L` does the same without running a program.
- Example: `clear`

### `history` (builtin)
- Prints numbered command history.
- Persists across sessions depending on your history settings.
- Example: `history` · `history | grep ssh`

### Special directory names
- `.` = current directory — `cd .` stays put.
- `..` = parent directory — `cd ..` goes up one level.
- Every directory contains `.` and `..`; you cannot create or remove them.
- Example: `cp file.txt ..`

### Tab completion
- `Tab` completes file, directory, command, and argument names.
- Press `Tab` twice to list all ambiguous completions.
- Example: `rm fi<Tab>` → `rm file.ext`

### History navigation
- `Up` / `Down` move backward/forward through previous commands.
- `Ctrl-R` searches history in reverse.
- Example: press `Up`, then `Enter` to rerun the last command.

### Hidden files (dotfiles)
- Any filename starting with `.` is hidden from `ls` and most file managers.
- `ls -a` shows them; `ls -A` shows them without `.` and `..`.
- Example: `touch .env` · `ls -a`

---

## 2. Files & directories

### `mv` (external) — move **or rename**
- First argument is the source, second is the destination.
- Renaming is just moving to a new name.
- ⚠️ Silently overwrites an existing destination — no confirmation, no trash.
- With more than two arguments, the last must be a directory.
- Example: `mv lesson44.ext lesson4.ext` · `mv *.sh done/` · `mv old.txt new.txt`

### `cp` (external)
- Copy a file or directory (`-r` for directories).
- Leaves the source in place, unlike `mv`.
- Example: `cp hello greet` · `cp -r src/ backup/`

### `mkdir` (external)
- Create a directory. `-p` creates missing parents.
- Example: `mkdir done` · `mkdir -p projects/bash/lib`

### `alias` (builtin)
- Create a shortcut for a command.
- `alias name='command args'`; quoting matters.
- `unalias name` removes it; `alias` with no args lists all.
- Example: `alias rm='rm -i'` · `alias ll='ls -lha'` · `unalias ll`
- ⚠️ Aliases cannot take real arguments; extra words are simply appended.
  - Broken expectation: `alias greet='echo hello $1'` — `$1` is not the caller's argument.
  - Use a function instead: `greet() { echo "hello $1"; }`

### `command` (builtin) / `\`
- Bypass an alias or function and run the real command.
- Example: `command ls` · `\ls`

### `file` (external)
- Identifies a file's type by content, not extension.
- Detects scripts from the shebang.
- Example: `file script` · `file /bin/rm` → executable binary

### `ln`? `rmdir`?
- Not covered in the course; use `rm -r` for directories and `mv`/`cp` for links' common use cases.

---

## 3. Viewing, searching & paging

### `cat` (external)
- Print a file's contents to stdout.
- Also concatenates multiple files.
- Example: `cat file.ext` · `cat /usr/share/dict/words` · `cat a.txt b.txt`

### `grep` (external)
- Print lines matching a pattern. With no filename it reads stdin.
- Regex anchors: `^` start of line, `$` end of line, `.` any single character.
- `-i` case-insensitive · `-o` print only the matched part · `-A N` N lines after · `-B N` N lines before · `-C N` N lines around · `-c` count matches · `-v` invert match · `-r` recursive.
- Example: `grep Dave /usr/share/dict/words`
- Example: `grep '^Dave' words` · `grep 'ly$' words` · `grep 'D.' file`
- Example: `grep -i -C 1 dave file` · `grep -oi 'd.' file`
- Flags can be combined in any order: `-oi` = `-io`.

### `less` (external)
- Pager for long output; better than `more` ("less is more").
- Keys: arrows, `PageUp`/`PageDown`, `j`/`k`, `/pattern` search, `n` next match, `N` previous, `q` quit.
- Example: `less /usr/share/dict/words` · `grep Dave words | less`
- `less -f` opens non-regular files such as process substitution output.

### `more` (external)
- Older pager with fewer features.
- Example: `more file.txt`

### `|` (pipe, operator)
- Connects stdout of the left command to stdin of the right command.
- Each side of a pipeline normally runs in its own subshell.
- Example: `cat file | grep Dave` · `ls | wc -l`

### `bat` (external, third-party)
- `cat` with syntax highlighting and line numbers.
- Example: `bat script.sh`

### Useless use of `cat` (UUOC)
- `cat file | grep x` works, but `grep x file` avoids an extra process.
- Prefer: `grep x file` · `while read -r l; do ...; done < file`

---

## 4. Documentation & command lookup

### `man` (external)
- Manual pages; usually opens in `less`.
- Sections: **1** commands, **2** system calls, **3** library functions, **5** file formats, **8** admin commands.
- `man 3 printf` gets the C library page; `man 5 passwd` gets the file-format page.
- Example: `man ls` · `man 3 printf` · `man 5 passwd` · `man strftime`

### `help` (builtin)
- Bash's own documentation for builtins, keywords, and syntax.
- `help -m` prints man-page-style output; `help -d` short descriptions.
- Example: `help history` · `help read` · `help [[` · `help ((` · `help trap`
- `help -m | less` browses all builtin help.

### `which` (external)
- Shows the path of an **external** command only.
- Returns nothing for builtins such as `history`.
- Example: `which ls` · `which history`

### `type` (builtin)
- Shows whether a name is an alias, function, builtin, keyword, or file — and where.
- `-a` shows every match in lookup order.
- Example: `type ls` · `type history` · `type -a ls`

### `compgen` (builtin)
- Lists completions; `-b` lists all Bash builtins.
- Example: `compgen -b` · `compgen -b | grep k` · `compgen -b | less`

### `$PATH`
- Colon-separated list of directories searched for external commands.
- "command not found" usually means the program is not in `$PATH` or not installed.
- Example: `echo "$PATH"` · `PATH=/bin:/usr/bin` · `export PATH="$PATH:$HOME/bin"`

### Command lookup order
1. Aliases
2. Functions
3. Builtins / keywords
4. Executables found in `$PATH`

Use `command name` or `\name` to skip aliases/functions.

### `kill` (builtin **and** external)
- Sends signals to processes. Exists both as a shell builtin and an external binary, so behavior/options can differ.
- Example: `kill 1234` · `kill -9 1234` (SIGKILL cannot be caught)
- See [Signals, jobs & FIFOs](#26-signals-jobs--fifos).

---

## 5. Variables, environment & quoting

### Assignment
- `name=value` — no spaces around `=`.
- `name="Dave Eddie"` — quote values containing spaces.
- Example: `foo=hello` · `name=Dave` · `count=3`

### `unset` (builtin)
- Remove a variable or function.
- `unset -f name` removes a function.
- Example: `unset foo` · `unset -f greet`

### `export` (builtin)
- Put a variable in the environment so child processes inherit it.
- Without `export`, it is only a shell variable.
- Example: `export EDITOR=vim` · `export PATH="$PATH:$HOME/bin"`

### Temporary environment variable
- Prefix a command with `VAR=value` to affect only that command.
- Example: `TZ=UTC date` · `baz=haha ./script`

### Common shell variables
| Variable | Meaning |
|---|---|
| `$PWD` | current working directory |
| `$OLDPWD` | previous directory (`cd -`) |
| `$HOME` / `~` | home directory |
| `$USER` | logged-in username |
| `$SHELL` | path to the current shell |
| `$HOSTNAME` | machine hostname |
| `$MACHTYPE` | machine/architecture type |
| `$PATH` | executable search path |
| `$IFS` | input field separator |
| `$PS1`, `$PS2`, `$PS4` | prompts (see [Interactive shell](#28-interactive-shell)) |
| `$SECONDS` | seconds since the shell started |
| `$EPOCHSECONDS` | current Unix time (Bash 5+) |
| `$EPOCHREALTIME` | current Unix time with microseconds (Bash 5+) |
| `$BASH_COMMAND` | command currently being executed (used with `trap DEBUG`) |
| `$PIPESTATUS` | exit statuses of the last pipeline |
| `$BASH_REMATCH` | regex capture results |

### `whoami` (external)
- Print the current username.
- Example: `whoami` → `dave`

### `uname` (external)
- Print OS name; `-a` prints all system information.
- Example: `uname` → `Darwin` · `uname -a`

### `id` (external)
- Show UID, GID, and supplementary groups.
- Example: `id` · `id dave`

### `hostname` (external)
- Print the machine's hostname; also available as `$HOSTNAME`.
- Example: `hostname`

### Quoting rules
- `"double quotes"` allow `$var` expansion but prevent word splitting/globbing.
- `'single quotes'` suppress all expansion — everything is literal.
- Unquoted expansions undergo word splitting and globbing.
- Always quote expansions: `"$var"`, `"${arr[@]}"`.
- Example: `echo "$USER"` vs `echo '$USER'`

### `$'...'` (ANSI-C quoting)
- Bash expands backslash escapes inside `$'...'`.
- Useful for tabs, newlines, ESC, and control characters.
- Example: `echo $'hello\tworld'` · `tab=$'\t'` · `IFS=$' \t\n'`
- `$'\e'` is the ESC byte (octal `\033`, hex `\x1b`).
- Quote the result when using it, or the tab/newline may be split into spaces.

### `declare` (builtin)
- Set attributes and inspect variables.
- `-p` print a reusable declaration · `-i` integer · `-a` indexed array · `-A` associative array.
- Example: `declare -p PATH` · `declare -i n=5` · `declare -A map`
- `declare -p arr` is the best way to inspect an array.

### `eval` (builtin)
- Re-parses a string as shell code and executes it.
- Mentioned as unnecessary for simply running a command stored in a variable; dangerous with untrusted input.
- Example: `cmd=ls; $cmd` (no `eval` needed) vs `eval "$cmd"` (avoid unless required).

---

## 6. Vim & file viewers

### `vim` / `nvim`
- Modal editor used throughout the course to write scripts.
- Open/create: `vim script.sh`
- Modes: normal (navigation) ↔ insert (`i`).
- Example: `vim hello.sh`

| Key | Action |
|---|---|
| `i` | insert mode before cursor |
| `Esc` | back to normal mode |
| `h j k l` | left, down, up, right |
| `:w` | write/save |
| `:q` | quit |
| `:wq` | save and quit |
| `dd` | delete current line |
| `.` | repeat last change |
| `yy` / `y` | yank (copy) line |
| `p` | paste |
| `o` / `O` | new line below / above, insert mode |
| `u` | undo |
| `V` then `d` | visual-line select and delete |
| `Ctrl-A` | increment number under cursor |
| `J` | join lines |

### `less` / `more`
- See [Viewing, searching & paging](#3-viewing-searching--paging).

### `htop` (external)
- Interactive process viewer; useful for watching CPU/memory.
- Example: `htop`

---

## 7. Scripts, permissions & checks

### Shebang
- First line of an executable script tells the OS which interpreter to use.
- `#!/usr/bin/env bash` is preferred because `env` finds `bash` in `$PATH`.
- Example:
```bash
#!/usr/bin/env bash
echo "hello"
```

### Running a script
- `bash script` runs it with Bash explicitly (no execute bit needed).
- `./script` runs it directly (requires execute permission and a valid shebang).
- Example: `bash hello.sh` · `chmod +x hello.sh && ./hello.sh`

### `chmod` (external)
- Change file permissions.
- `+x` add execute · `-x` remove execute · `755` = owner rwx, group rx, others rx.
- Example: `chmod +x script.sh` · `chmod 755 script` · `chmod -x bomb`

### `ls -l` (external)
- Long listing shows permissions, owner, group, size, and modification time.
- Example: `ls -l script.sh` → `-rwxr-xr-x ...`

### `bash -n` / `bash -x` / `bash -u`
- `-n` syntax-check only, do not execute.
- `-x` trace each command as it runs.
- `-u` error on undefined variables.
- Example: `bash -n script` · `bash -x script` · `bash -u script`
- `-n` is static; `-u` is a runtime check.

### `shellcheck` (external)
- Static analyzer for shell scripts; reports bugs and style issues with wiki links.
- Example: `shellcheck script.sh`

### `file` (external)
- Confirms what the script is, based on shebang/content.
- Example: `file script` → "Bourne Again shell script"

### Scripts are just commands
- A Bash script is a series of commands executed top to bottom.
- No extension is required; `script` and `script.sh` behave the same.
- Example: `mv script.sh script`

---

## 8. Input & arguments

### `read` (builtin)
- Read one line from stdin into one or more variables.
- `-p "prompt"` print a prompt · `-r` raw (do not interpret backslashes) · `-a array` split into an array · `-u FD` read from a file descriptor.
- Example: `read name` · `read -p "Name: " name` · `read -r line` · `read -ra fields`
- Always prefer `-r`; otherwise backslashes are mangled.
- Last variable receives the rest of the line if there are more fields than variables.

### `yes` (external)
- Endlessly prints `y` (or a supplied string).
- Useful for auto-answering prompts; use with care.
- Example: `yes | ./install.sh` · `yes no | ./script`

### Positional parameters
- `$1`, `$2`, … individual arguments.
- `$@` all arguments as separate words — quote it: `"$@"`.
- `$*` all arguments as one string (joined by first char of `IFS`).
- `$#` number of arguments.
- `$?` exit status of the last command.
- `$0` script name.
- Example: `name=$1` · `for arg in "$@"; do echo "$arg"; done` · `echo "$#"`

### `shift` (builtin)
- Discard `$1` and shift all remaining arguments left.
- Common pattern: take the subcommand, then pass the rest.
- Example:
```bash
command=$1
shift
case "$command" in
  run) run "$@" ;;
  *)   echo "unknown command" >&2; exit 1 ;;
esac
```

### `set --` (builtin)
- Manually set positional parameters; `--` ends option processing.
- Example: `set -- a b c; echo "$1 $2 $3"` → `a b c`

### `while read` loop
- Process input line by line.
- Use `-r`; add `|| [[ -n $line ]]` to catch a final line without a trailing newline.
- Example:
```bash
while read -r line; do
  echo "got: $line"
done < file.txt
```
- Piping into `while` runs the loop in a subshell, so variable changes are lost:
  `cat file | while read -r l; do ((i++)); done` — `i` stays 0 in the parent.
  Prefer redirection: `while read -r l; do ((i++)); done < file`.

---

## 9. Functions

### `name() { ... }`
- Define a function; it behaves like a small command.
- Arguments are still `$1`, `$2`, `$@`.
- Example:
```bash
greet() {
  local name=$1
  echo "hello $name"
}
greet Dave
```

### `local` (builtin)
- Keep a variable scoped to the function; otherwise assignments are global.
- Example: `local name=$1` · `local i`

### `return` (builtin)
- Set the function's exit status (0–255). Does not print anything.
- `return 256` wraps to `0`; `return 300` wraps to `44`.
- Outside a function or sourced file, `return` is an error — use `exit`.
- Example: `return 0` · `return 5`

### Function body in a subshell
- `greet() ( ... )` runs the body in a subshell; it cannot modify parent variables.
- Example: `greet() ( name=$1; echo "hello $name" );`

### Capturing function output
- Functions write to stdout; capture or pipe it like any command.
- Example: `msg=$(greet Dave)` · `greet Dave | less`

### Aliases vs functions
- Aliases are text substitutions and cannot use `$1` meaningfully.
- Functions take real arguments, support `local`, and can `return` a status.

---

## 10. Conditionals & tests

### `if` / `then` / `elif` / `else` / `fi`
- Runs commands based on exit status (0 = true/success).
- Example:
```bash
if [[ -f file.txt ]]; then
  echo "file exists"
elif [[ -d dir ]]; then
  echo "directory exists"
else
  echo "neither"
fi
```

### `[[ ... ]]` (keyword) — preferred in Bash
- Bash conditional expression; better parsing than `[ ]`.
- No word splitting or glob expansion on the left side; no need to quote in most cases.
- Right side of `==` / `!=` is a **glob pattern** unless quoted.
- Example: `[[ -f file ]]` · `[[ $name == D* ]]` · `[[ $name == "D*" ]]` (literal)
- Regex: `[[ $input =~ ^(Dave|Joe)$ ]]` — see [Regex & mapfile](#25-regex--mapfile).

### `[ ... ]` (builtin) / `test` (builtin)
- POSIX-style test; same operators as `[[ ]]`, but stricter quoting rules.
- `[` requires a closing `]`; `/bin/[` is also a real executable.
- `[[ ]]` is preferred in Bash; use `[ ]` only for POSIX compatibility.
- Example: `[ -f file ]` · `test -f file` · `[ "$a" = "$b" ]`

### String tests
| Test | Meaning |
|---|---|
| `-z "$s"` | string is empty |
| `-n "$s"` | string is not empty |
| `"$a" = "$b"` / `==` | equal (POSIX `=`; Bash also `==`) |
| `"$a" != "$b"` | not equal |
| `"$a" < "$b"` | lexicographic comparison (quotes required in `[ ]`) |
| `!` | negate a test |

### File tests
| Test | Meaning |
|---|---|
| `-e` | exists |
| `-f` | exists and is a regular file |
| `-d` | exists and is a directory |
| `-s` | exists and is non-empty |
| `-b` | block special file |
| `-r` / `-w` / `-x` | readable / writable / executable |
| `-t FD` | file descriptor is a terminal (see `[ -t 1 ]`) |

### Numeric tests
| Test | Meaning |
|---|---|
| `-eq` / `-ne` | equal / not equal |
| `-lt` / `-le` | less than / less or equal |
| `-gt` / `-ge` | greater than / greater or equal |

- Gotcha: `[[ 10 > 9 ]]` compares **strings** lexicographically (false).
- Use `(( 10 > 9 ))` or `[ 10 -gt 9 ]` for numbers.

### `(( ... ))` arithmetic test
- True when the arithmetic result is nonzero.
- Example: `(( b > a ))` · `(( i >= 10 ))`

### `true` / `false` (builtins)
- `true` always returns success (0); `false` always returns failure (1).
- Example: `if true; then echo yes; fi` · `if false; then echo no; fi`

### `:` (builtin)
- Null command; does nothing and returns success.
- Bash's equivalent of Python `pass`.
- Example: `:` · `while read -r line; do :; done`

### Commands as conditions
- Any command can be used directly in `if`/`while`; its exit code is the condition.
- Example: `if ls; then echo "ls worked"; fi`
- `if grep -q pattern file; then ...; fi`

### `!` (negation)
- Inverts a test or command status.
- Example: `[[ ! -f file ]]` · `if ! grep -q x file; then echo missing; fi`

### `&&` / `||` (operators)
- `a && b` runs `b` only if `a` succeeds; `a || b` runs `b` only if `a` fails.
- Example: `mkdir -p out && cd out` · `grep x file || echo "not found"`

---

## 11. Loops

### `for ... in ...; do ...; done`
- Iterate over a list of words, globs, or expansions.
- Example:
```bash
for thing in foo bar baz; do
  echo "thing is $thing"
done
```
- Iterate arguments: `for arg in "$@"; do ...; done`
- Iterate an array: `for x in "${arr[@]}"; do ...; done`
- With no `in`, Bash iterates positional parameters: `for arg; do echo "$arg"; done`

### Brace ranges in `for`
- `{1..5}`, `{a..f}`, `{1..10..2}` expand before the loop runs.
- Example: `for i in {1..5}; do echo "$i"; done`
- ⚠️ `{1..$max}` does **not** expand the variable; use a C-style loop or `seq`.

### C-style `for`
- Arithmetic loop with init, condition, and increment.
- Example:
```bash
for ((i=0; i<=max; i++)); do
  echo "$i"
done
```
- Step by 2: `for ((i=0; i<=10; i+=2)); do echo "$i"; done`

### `while ...; do ...; done`
- Repeat while the condition succeeds.
- Example:
```bash
while [[ -f file.txt ]]; do
  echo "still exists"
  sleep 1
done
```

### `until ...; do ...; done`
- Repeat until the condition succeeds (opposite of `while`).
- Example:
```bash
until [[ -f file.txt ]]; do
  echo "waiting"
  sleep 1
done
```

### `sleep` (external)
- Pause for N seconds (fractions allowed).
- Example: `sleep 1` · `sleep 0.5`

### `continue` (builtin)
- Skip to the next iteration of the loop.
- Example:
```bash
for f in *; do
  [[ $f == *.tmp ]] && continue
  echo "$f"
done
```
- `break` exits the loop entirely (standard Bash; used sparingly in the course).

### `seq` (external)
- Generate a sequence of numbers.
- `seq N` = 1..N · `seq START END` · `seq START STEP END`.
- Example: `seq 5` · `seq 1 10` · `seq 1 2 10` (1,3,5,7,9)
- Bash brace expansion `{1..10}` avoids forking `seq`.

---

## 12. Redirection & file descriptors

Every process has three standard file descriptors:

| FD | Name | Default |
|---|---|---|
| `0` | stdin | keyboard |
| `1` | stdout | terminal |
| `2` | stderr | terminal |

### Operators
- `> file` — redirect stdout, **truncating/overwriting** the file first.
- `>> file` — append stdout (creates the file if missing).
- `< file` — redirect stdin from a file.
- `2> file` — redirect stderr.
- `&> file` — redirect both stdout and stderr (Bash).
- `2>&1` — make stderr go where stdout currently points.
- `1> file` — explicit stdout redirect.
- `> /dev/null` — discard stdout; `2> /dev/null` discard stderr.
- `> /dev/null 2>&1` — discard both.
- `2>&1 > /dev/null` — stderr still goes to the terminal (order matters: left to right).
- Example: `echo hello > file.txt` · `echo more >> file.txt` · `cmd > out 2> err`

### `>&2`
- Write to stderr; used for error messages so they are not captured by `$(...)`.
- Example: `echo "name required" >&2`

### `$()` captures stdout only
- Stderr still reaches the terminal unless redirected.
- Example: `out=$(cmd 2>/dev/null)`

### Here-string `<<<`
- Feed a string/variable to a command's stdin.
- Example: `while read -r w; do echo "$w"; done <<< "$words"`
- `cat <<< "hello"` prints `hello`.

### Why `>` truncates early
- Bash opens/truncates the output file **before** running the command.
- So a failing command still destroys the old contents.
- Example: `grep x missing > out.txt` leaves `out.txt` empty.

---

## 13. Case statements

### `case ... in ... esac`
- Multi-way pattern match; first match wins.
- `;;` end branch · `;&` fall through to the next branch unconditionally · `;;&` continue testing later patterns.
- `|` separates alternatives; `*` is the catch-all default.
- Example:
```bash
case "$1" in
  start|run) echo "starting" ;;
  stop)      echo "stopping" ;;
  *)         echo "usage: $0 start|stop" >&2; exit 1 ;;
esac
```
- Patterns support globs: `D*|B*) echo "hello" ;;`
- `case` does not use `break`; `;;` itself ends the branch.

---

## 14. Arrays

### Indexed arrays
- Zero-based; declare with parentheses.
- Example: `arr=(foo bar baz)`
- Access one element: `${arr[0]}` · last element: `${arr[-1]}`
- Missing elements are empty; arrays may be sparse: `arr[45]=buddy`
- Append: `arr+=(buddy guy joe)`
- Copy: `second=("${first[@]}")`

### Expanding arrays
- `"${arr[@]}"` — each element as a separate word (use this for loops).
- `"${arr[*]}"` — all elements joined into one string using the first char of `IFS`.
- `"${#arr[@]}"` — number of elements.
- `"${!arr[@]}"` — indices/keys.
- `${#arr}` — string length of element 0 (not the array count).
- Example: `for x in "${arr[@]}"; do echo "$x"; done`

### `declare` arrays
- `declare -a arr` — indexed array (default).
- `declare -A map` — associative array (Bash 4+).
- `declare -p arr` — print attributes and contents.
- Example:
```bash
declare -A shells
shells["dave"]="/bin/bash"
echo "${shells[dave]}"
```

### Associative arrays
- String-keyed hash map; requires `declare -A`.
- Access: `${map[key]}`; variable key needs `$`: `${map[$key]}`.
- Iterate values: `"${map[@]}"`; iterate keys: `"${!map[@]}"`.
- Feature-check instead of version-check:
```bash
declare -A map 2>/dev/null || { echo "Bash 4+ required" >&2; exit 1; }
```
- Example: `for key in "${!map[@]}"; do echo "$key = ${map[$key]}"; done`

### Array slices and bulk edits
- Slice: `${arr[@]:1}` (from index 1) · `${arr[@]:0:2}` (first two).
- Replace in every element: `${arr[@]//a/o}` · strip suffix: `${arr[@]%z}` · strip prefix: `${arr[@]#b}`.

---

## 15. IFS

### `$IFS` (Internal Field Separator)
- Characters Bash uses for word splitting and for joining with `"${arr[*]}"`.
- Default: space, tab, newline.
- `IFS=,` joins array elements with commas and splits input on commas.
- Example: `IFS=,; echo "${arr[*]}"` · `IFS=:; echo "${arr[*]}"`
- Unset restores default behavior: `unset IFS`
- Scope it in a subshell to avoid leaking:
  `( IFS=,; echo "${arr[*]}" )`
- Per-command scoping with `read`:
  `while IFS=: read -r user pass uid gid gecos home shell; do ...; done < /etc/passwd`
- Use `IFS= read -r line` to read a whole line without trimming leading/trailing whitespace.

---

## 16. Command substitution

### `$(...)` (preferred)
- Run a command and substitute its stdout into the current command.
- Nests cleanly and works inside double quotes.
- Example: `thing=$(uname -a)` · `echo "today is $(date)"`
- Example: `files=$(ls)` — beware word splitting; prefer arrays.

### Backticks (legacy)
- `` thing=`uname -a` `` — old syntax; nesting requires escaped backticks.
- Prefer `$()` always.
- Example: `` echo "`whoami`" ``

### Subshell scope
- Command substitution runs in a subshell, so variable changes do not persist.
- Example: `x=$(myfunc)` — if `myfunc` sets `i=6`, the caller's `i` is unchanged.
- Exit status of `$(...)` is the command's status: `out=$(cmd); code=$?`
- Bash 5.3+ has `${ cmd; }` to run in the current shell (spaces after `{` and before `}` required):
  `${ myfunc; }` — then `myfunc` can modify the caller's variables.

### Don't confuse with process substitution
- `$(cmd)` captures text.
- `<(cmd)` produces a file-like path.
- See [Process substitution](#18-process-substitution).

---

## 17. Arithmetic

### `$(( expression ))`
- Evaluate arithmetic and substitute the result.
- Example: `x=$((2 + 2))` · `echo $((57 * 2))` · `max=$((a > b ? a : b))`

### `(( expression ))`
- Evaluate arithmetic for side effects; sets `$?` (0 if result nonzero, 1 if zero).
- No `$` needed on variable names.
- Example: `((i++))` · `((i *= 5))` · `if (( b > a )); then ...; fi`

### `let` (builtin)
- Older arithmetic builtin; `help let` lists operators.
- Example: `let i++` · `let "x = 2 + 3"`

### Operators
- `+ - * / % **` · `++ --` · `+= -= *= /= %=` · `<< >> & | ^ ~ !` · `&& ||` · `?:`.
- Example: `$((57 ** 2))` → `3249` · `$((a & b))` · `$((10#08))` → `8`

### Number bases
- Leading `0` = octal: `$((010))` = 8; `$((08))` is an error.
- `0x` = hex: `$((0xFF))` = 255.
- `base#number`: `$((2#1010))` = 10 · `$((16#ff))` = 255 · `10#08` forces decimal 8.

### Gotchas
- Non-numeric strings evaluate to 0: `a=hello; echo $((a + 1))` → `1`.
- `((i++))` returns 1 when the old value was 0; under `set -e` this can abort a script.
- `declare -i n` marks a variable as integer, but it is easy to misuse; prefer `(( ))`.

---

## 18. Process substitution

### `<(command)`
- Presents a command's output as a readable file path.
- Example: `cat <(uname)` · `diff <(ls dir1) <(ls dir2)`
- Example:
```bash
while read -r word; do
  echo "$word"
done < <(grep d /usr/share/dict/words)
```
- `less -f <(uname)` opens the non-regular "file".
- Caveat: the producer's exit status is hard to observe — a failing `grep` inside `<()` may look like empty input.

### `>(command)`
- Reverse process substitution: send output to a command's stdin.
- Example: `echo hello > >(cat)`

### Here-string vs process substitution
- `<<< "$var"` feeds a variable as stdin.
- `< <(cmd)` feeds a command's output as stdin.
- `< file` feeds a file as stdin.

---

## 19. Exit codes, pipelines & debugging

### `$?`
- Exit status of the last command: `0` = success, nonzero = failure.
- Read it **immediately**; the next command overwrites it.
- Example: `grep x file; echo $?` · `out=$(cmd); code=$?`

### `exit` / `return`
- `exit N` ends the script/shell with status N.
- `return N` ends a function or sourced file.
- Status is 8-bit: 0–255 (`return 300` → 44, `return 256` → 0).
- Example: `exit 1` · `return 0`

### `PIPESTATUS`
- Array of exit statuses for every command in the last pipeline.
- Read it immediately.
- Example:
```bash
(exit 4) | (exit 7) | (exit 100) | (exit 0)
echo "${PIPESTATUS[@]}"   # 4 7 100 0
```

### `set -o pipefail`
- Make a pipeline return the rightmost nonzero status instead of just the last command's status.
- Example: `set -o pipefail`
- Without it, `false | true` returns 0.

### `set -e` (errexit)
- Exit when a command fails.
- ⚠️ `((i++))` can trigger it on the first iteration when the old value is 0.
- Example: `set -e`

### `set -u` (nounset)
- Error on use of an undefined variable.
- Example: `set -u` · `echo "${maybe:-default}"` to supply a default.

### `set -x` / `set +x` (xtrace)
- Print each command before executing it; `+x` turns it off.
- `PS4` controls the debug prefix (default `+ `).
- Example:
```bash
set -x
cp a b
set +x
```
- `PS4='hello: '` changes the prefix.

### `time` (keyword / external)
- Time a command; reports real, user, and system time.
- As the leftmost word, Bash's `time` keyword is used. After `sudo`, the external `/usr/bin/time` runs instead — order matters.
- `-p` gives POSIX output.
- Example: `time ls` · `time -p grep d words` · `time sudo whoami` vs `sudo time whoami`

### `bash -x` vs `set -x`
- `bash -x script` traces from the start.
- `set -x` / `set +x` toggles tracing at runtime.

### `bash -n`, `bash -u`, `shellcheck`
- See [Scripts, permissions & checks](#7-scripts-permissions--checks).

---

## 20. Sourcing files

### `source` / `.` (builtins)
- Execute a file in the **current** shell, so functions/variables persist.
- `.` is the POSIX synonym.
- Example: `source lib/greetings` · `. lib/greetings`
- Fail fast if the library is missing: `source lib/greetings || exit 1`
- Newer Bash supports `source -p name`, searching colon-separated directories (e.g. `LIB_DIR`).

### Direct-execution guard
- Detects whether a file is being run directly or sourced.
- Example:
```bash
if ! (return 0 2>/dev/null); then
  main "$@"
fi
```
- When sourced, `return` succeeds; when executed, it fails and `main` runs.

### `export` vs `source`
- `export` shares variables with **child** processes.
- `source` runs code in the **current** shell.

---

## 21. Text-processing utilities

### `tr` (external)
- Translate or delete characters one-for-one.
- Does not understand words or regex; only character sets.
- Example: `echo "$PATH" | tr ':' '\n'` · `tr ',' '\t' < data.csv` · `tr 'ABC' 'XYZ'`
- `-d` deletes characters: `tr -d '\r' < file`

### `cut` (external)
- Extract fields from each line.
- `-d DELIM` delimiter · `-f LIST` 1-indexed fields (`1`, `1,3`, `3-`).
- Default delimiter is tab.
- Example: `cut -d, -f1 data.csv` · `cut -d: -f1,3 /etc/passwd` · `cut -d: -f3- /etc/passwd`

### `sed` (external)
- Stream editor; `s/find/replace/` substitution.
- `-e` for multiple expressions; any delimiter can be used.
- Example: `sed 's/Dave/buddy/' file` · `sed -e 's/a/A/' -e 's/b/B/' file`
- Path-friendly delimiter: `sed 's#/bin/bash#/bin/fish#' file`

### `awk` (external)
- Pattern/action language; splits fields on whitespace by default.
- `-F` sets the field separator · `$0` whole line · `$1`, `$2`, … fields · `$NF` last field.
- Example: `awk -F: '{print $1}' /etc/passwd`
- Example: `awk -F: '$1 == "Dave" {print $1, $7}' /etc/passwd`

### `sort` (external)
- Sort lines lexicographically; `-n` numeric · `-r` reverse · `-u` unique.
- Example: `sort file` · `sort -n numbers` · `... | sort | uniq`

### `uniq` (external)
- Remove **adjacent** duplicate lines; input must be sorted first.
- `-c` prefix each line with its count.
- Example: `sort file | uniq` · `sort file | uniq -c`

### `wc` (external)
- Count lines/words/characters.
- `-l` lines · `-w` words · `-c` bytes (`-m` characters).
- Example: `wc -l file` · `wc -w file` · `wc -c file`

### `find` (external)
- Recursively find files; recurses by default.
- `-type f|d|l` · `-name 'pattern'` · `-maxdepth N` · `-exec cmd {} \;` · `-print0`.
- Example: `find . -type f -name '*.txt'`
- Example: `find . -type f -exec echo "found" {} \;`
- Safe deletion: `find . -name '*.tmp' -print0 | xargs -0 rm`

### `xargs` (external)
- Build command lines from stdin; appends arguments by default.
- `-0` reads NUL-separated input (pairs with `find -print0`); `-n` limits args per command.
- Example: `find . -name '*.log' | xargs rm`
- Example: `find . -print0 | xargs -0 rm`

### `nl` (external)
- Number lines.
- Example: `nl file.txt` · `(echo hello; echo world) | nl`

### `basename` / `dirname` (external)
- `basename` strips the directory; `dirname` strips the filename.
- Example: `basename /home/dave/foo.ext` → `foo.ext`
- Example: `dirname /home/dave/foo.ext` → `/home/dave`
- Bash expansions can replace them: `${path##*/}` and `${path%/*}`.

### `seq` (external)
- See [Loops](#11-loops).

### `diff` / `colordiff` (external)
- Show differences between files; `colordiff` colorizes.
- Example: `diff a.txt b.txt` · `diff <(ls dir1) <(ls dir2)`

### `rg` (ripgrep) / `ag`
- Faster grep alternatives used in the course's shell setup.
- `rg --passthru pattern file` highlights matches while printing the whole file.
- Example: `rg --passthru bar file.txt`

### `curl` (external)
- Fetch a URL; progress bars are suppressed when output is not a terminal.
- Example: `curl https://example.com` · `curl -s URL > file`

### `ssh` (external)
- Log in to a remote machine.
- Example: `ssh user@host` · `ssh void`
- `~.` (Shift-~ then `.`) is an SSH escape to drop a hung session; `Ctrl-D` sends EOF.

### `sudo` (external)
- Run a command with elevated privileges.
- Example: `sudo whoami` → `root` · `sudo apt-get update`

### User/account tools
- `id` — UID/GID/groups: `id`
- `finger` — user info including login shell (not portable): `finger dave`
- `chsh` — change login shell: `chsh -s /bin/bash`
- `usermod` — modify an account: `sudo usermod -s /bin/bash dave`

### `/etc/passwd` fields
`name:password:UID:GID:GECOS:home:shell` — seven colon-separated fields.
- Read it with `IFS=: read -r name pass uid gid gecos home shell`.
- Encrypted passwords normally live in `/etc/shadow`, not `/etc/passwd`.

---

## 22. Parameter expansion

### Defaults and errors
| Form | Meaning |
|---|---|
| `${var:-default}` | default if unset **or empty** |
| `${var-default}` | default only if unset |
| `${var:=default}` | assign default if unset/empty |
| `${var:?message}` | exit with message if unset/empty |
| `${var?message}` | exit with message if unset |

- Example: `name=${1:-Steve}` · `name=${1:-$USER}` · `name=${1:?You must supply a name}`

### Length and case
- `${#s}` — string length in characters.
- `${s^}` / `${s^^}` — uppercase first / all characters.
- `${s,}` / `${s,,}` — lowercase first / all characters.
- `${s^^D}` — uppercase all `D`s; `${s^^[DA]}` pattern-based.
- Example: `s="Dave Eddie"; echo "${#s}"` → 10 · `echo "${s^^}"` → `DAVE EDDIE`

### Replacement
- `${path/a/o}` — replace first `a` with `o`.
- `${path//a/o}` — replace all.
- `${path//[af]/5}` — replace any `a` or `f` with `5`.
- `${path//d/_&_}` — `&` inserts the matched text.
- `${path//d/\&}` — escaped `&` is a literal ampersand.

### Prefix/suffix stripping
| Form | Result |
|---|---|
| `${path#*/}` | remove shortest prefix through first `/` |
| `${path##*/}` | remove longest prefix — basename |
| `${path%/*}` | remove shortest suffix from last `/` — dirname |
| `${path%%/*}` | remove longest suffix from first `/` |

- Example: `p=/home/dave/foo.ext` · `${p##*/}` → `foo.ext` · `${p%/*}` → `/home/dave`

### Substrings
- `${s:0}` from offset 0 · `${s:1}` from offset 1 · `${s:1:2}` offset+length.
- Negative offsets need a space: `${s: -1}` (last char), `${s: -2}`.
- `${s:1:-1}` drops the first and last character.
- Example: `for ((i=0; i<${#s}; i++)); do c=${s:i:1}; echo "$c"; done`

### Transformations (Bash 4.4+)
- `${s@Q}` — shell-quoted form.
- `${s@A}` — shell-quoted assignment form.
- `${s@U}` — uppercase transformation.
- Example: `printf '%s\n' "${s@Q}"`

### Array expansions
- `${arr[@]:1}` — slice from index 1.
- `${arr[@]:0:2}` — first two elements.
- `${arr[@]//a/o}` — replace in every element.
- `${arr[@]%z}` / `${arr[@]#b}` — strip suffix/prefix per element.

---

## 23. Globbing & brace expansion

### Basic globs (filesystem)
- `*` — any characters except `/`.
- `?` — exactly one character.
- `[abc]` — one character from the set.
- `[a-z]` — one character from the range.
- Example: `ls files/*.ext` · `ls files/ba??.x*` · `ls files/b[arz]*`
- Globs are expanded by the shell **before** the command runs.
- Unmatched globs stay literal unless `nullglob` is set.
- Dotfiles are not matched by `*` unless `dotglob` is set or you write `.*`.

### Brace expansion (pure strings)
- `{a,b,c}` expands to separate arguments.
- `{1..5}` numeric range · `{a..f}` alphabetic range · `{1..10..2}` step.
- Brace expansion does **not** consult the filesystem and does **not** expand variables.
- Example: `echo {hello,world}` · `echo myfile.{txt,jpeg,mov}` · `echo {1..10..2}`
- Example: `touch foo{bar,baz}.{jpeg,txt}` · `arr=({a,b}.{txt,jpeg})`
- Quote braces to suppress expansion: `echo '{a,b}'`

### Extended globbing (`shopt -s extglob`)
- `?(pattern)` zero or one · `*(pattern)` zero or more · `+(pattern)` one or more.
- `@(pattern)` exactly one · `!(pattern)` anything except the pattern.
- Example: `ls files/?(foo|bar).ext` · `ls files/@(foo|bar)` · `ls files/!( *.ext )`

### `shopt` (builtin)
- Set/unset shell options: `-s` enable, `-u` disable.
- `shopt` with no args lists them; `shopt extglob` queries one.
- Options taught:
  - `nullglob` — unmatched globs expand to nothing instead of staying literal.
  - `dotglob` — `*` also matches hidden dotfiles.
  - `globstar` — `**` matches recursively.
  - `extglob` — extended pattern operators.
  - `checkwinsize` — update window size after commands.
- Example: `shopt -s nullglob` · `shopt -u nullglob` · `shopt -s dotglob` · `shopt -s globstar`
- Scope changes in a subshell so they do not leak: `( shopt -s nullglob; ... )`

### Globstar
- `**` with `shopt -s globstar` recurses into subdirectories.
- Example: `printf '%s\n' **/*.txt` (similar to `find . -name '*.txt'`)
- Without globstar, `**` behaves like `*`.

### Globbing pitfalls
- `for f in $(ls)` is wrong: word splitting breaks on spaces/newlines.
- Use `for f in ./files/*` or `find ... -print0`.
- `ls | wc -l` counts newlines, not files; a filename containing a newline inflates the count.

---

## 24. printf & date

### `printf` (builtin)
- Formatted output; the first argument should be a format string you control.
- Does not add a newline unless the format contains `\n`.
- Format is reused for each remaining argument.
- Example: `printf 'hello %s\n' Dave` · `printf '%s\n' a b c`
- Never pass untrusted data as the format string: `printf "$user_input"` is dangerous — use `printf '%s' "$user_input"`.

### Specifiers
| Spec | Meaning |
|---|---|
| `%s` | string |
| `%5s` / `%-5s` | right/left justified in 5 columns |
| `%*s` | width taken from an argument |
| `%d` | integer |
| `%05d` | zero-padded integer |
| `%q` | shell-safe quoted string |
| `%Q` | like `%q`, with precision applied before quoting |
| `%b` | interpret backslash escapes in the argument |
| `%(FORMAT)T` | `strftime`-style date |
| `-v var` | write result into a variable |

- Example: `printf '<%5s>\n' a` · `printf '%05d\n' 6`
- Example: `printf '%q\n' 'foo$bar'` · `printf '%b' '\x61'` → `a`
- Example: `printf -v msg 'hello %s' Dave` → `msg="hello Dave"`

### Number bases in printf
- `%d` treats a leading zero as octal: `010` → 8, `06` → 6.
- `08` and `09` are errors because 8/9 are invalid octal digits.
- `0x` means hex: `0x0A` → 10, `0xFF` → 255.
- Example: `printf '%d\n' 010` · `printf '%d\n' 0xFF` · `printf '%06d\n' 6` → `000006`

### `date` (external)
- Print/format the current date and time.
- `date +FORMAT` uses `strftime` specifiers (`%Y %m %d %H %M %S %F %A %B`).
- Format strings are not fully portable across `date` implementations.
- Example: `date` · `date +%Y-%m-%d` · `date +%s` (epoch seconds)
- Store a reusable format: `fmt='%Y-%m-%d %H:%M:%S'; date +"$fmt"`
- `man strftime` lists all specifiers.

### Bash-native date formatting
- `printf '%(%Y-%m-%d %H:%M:%S)T\n' -1` — `-1` = now.
- `-2` = shell start time; `0` or a positive value = that Unix timestamp.
- Example: `printf '%(%s)T\n' -1` · `printf '%(%F)T\n' 1000000000`
- Avoids forking `date`.

### Time variables
- `$SECONDS` — seconds since the shell started.
- `$EPOCHSECONDS` — current Unix time (Bash 5+).
- `$EPOCHREALTIME` — current Unix time with microseconds (Bash 5+).

---

## 25. Regex & mapfile

### `[[ string =~ regex ]]`
- Bash built-in regex match (POSIX Extended Regular Expressions).
- Put the regex in a variable to avoid quoting surprises: `re='^(Dave|Joe)$'`.
- Quoting the regex forces a literal match — usually not what you want.
- Example:
```bash
re='^(Dave|Joe)$'
if [[ $input =~ $re ]]; then
  echo "match"
fi
```

### `BASH_REMATCH`
- Array of match results: `[0]` full match, `[1]`… capture groups.
- Example: `printf '%s\n' "${BASH_REMATCH[@]}"`

### Regex pieces taught
- `^` start · `$` end · `.` any char · `.*` greedy anything.
- `( )` group · `|` alternation · `[0-9]` range · `{4}` exact repetition.
- Escape a literal dot: `\.`.
- Example: `re='^[0-9]{4}-[0-9]{2}-[0-9]{2}$'`

### `mapfile` / `readarray` (builtins)
- Read lines from stdin into an array, one element per line.
- `readarray` is an exact synonym.
- `-t` strip the trailing delimiter/newline · `-n N` read only N lines.
- `-C callback` run a function per chunk · `-c N` chunk size (default 5000).
- Default array name is `MAPFILE`.
- Example: `mapfile -t lines < data.txt`
- Example: `mapfile -t -C process -c 1 arr < data.txt`
- Manual alternative: `while read -r line; do arr+=("$line"); done < file`

---

## 26. Signals, jobs & FIFOs

### `trap` (builtin)
- Run code when a signal or shell event occurs.
- `trap -l` lists trappable signals.
- `trap cleanup EXIT` runs on script exit (also on normal exit).
- `trap 'echo "debug: $BASH_COMMAND"' DEBUG` runs before every command (programmable `set -x`).
- `trap '' INT` ignores Ctrl-C; `trap - INT` restores default.
- Example:
```bash
cleanup() { echo "bye"; }
trap cleanup EXIT
```
- SIGKILL (`9`) cannot be trapped.

### Signals taught
| Signal | Number | Meaning |
|---|---|---|
| `SIGINT` | 2 | Ctrl-C |
| `SIGTERM` | 15 | default `kill` |
| `SIGKILL` | 9 | force kill; cannot be trapped |
| `SIGTSTP` | — | Ctrl-Z, suspend |
| `SIGWINCH` | — | terminal resize |
| `SIGINFO` | — | Ctrl-T on macOS; not on all systems |

### Background jobs
- `cmd &` — run in the background.
- `Ctrl-Z` — suspend the foreground job (SIGTSTP).
- `jobs` — list jobs and their numbers.
- `bg` — resume the suspended job in the background.
- `fg` — bring a job to the foreground.
- `kill %1` — kill job number 1; bare `%` means the most recent background job.
- Example: `./server &` · `jobs` · `fg %1` · `kill %2`

### `exec` (builtin)
- Replace the current shell process with a command (no new process).
- `exec bash` re-executes the shell (used to reload `.bashrc`).
- With redirections it opens file descriptors: `exec 3>/dev/null`.
- Auto-assigned FD: `exec {fd}<>pipe`.

### Named pipes / FIFOs
- `mkfifo pipe` — create a FIFO on the filesystem.
- `echo hello > pipe` blocks until a reader opens it.
- `cat pipe` blocks until a writer writes.
- Readers usually need a loop: `while true; do read -r line < pipe; ...; done`.
- `read -u FD var` reads from a specific already-open descriptor.
- Example:
```bash
mkfifo pipe
exec {fd}<>pipe
printf 'hello\n' >&$fd
read -u "$fd" line
echo "$line"
rm pipe
```

---

## 27. Colors & terminal control

### ANSI escape sequences
- ESC is hex `1B`, octal `033`, decimal 27; Bash writes it as `\e` or `$'\e'`.
- `\e[1m` bold · `\e[0m` reset all attributes.
- Foreground colors `\e[3Xm`: 30 black, 31 red, 32 green, 33 yellow, 34 blue, 35 magenta, 36 cyan, 37 white.
- Background colors `\e[4Xm`: 40–47.
- `\e[7m` reverse video; underline/italic/blink/dim also exist.
- 256 colors: `\e[38;5;Nm` (N 0–255).
- Truecolor: `\e[38;2;R;G;Bm`.
- Example: `printf '\e[1;31mred bold\e[0m\n'`
- Example: `printf '\e[38;5;%dmcolor %d\e[0m\n' "$i" "$i"`
- Always reset with `\e[0m`, or color leaks into the next command.

### `tput` (external)
- Portable terminal capabilities via terminfo.
- `tput bold` · `tput setaf 1` (foreground) · `tput sgr0` (reset) · `tput reset`.
- `reset` (external) resets a terminal left in a broken state.
- Example: `tput setaf 3; echo hi; tput sgr0`
- Arguments differ between terminfo implementations (Linux vs FreeBSD), so test portability.

### Cursor/screen control
- `\e[7` save cursor · `\e[8` restore cursor.
- `\e[ROW;COLH` move cursor (e.g. `\e[20;20H`).
- `\e[2J` clear screen · `\e[H` cursor home · `\e[3J` clear scrollback.
- Example: `printf '\e[20;20Hhello\e[8'` · `printf '\e[H\e[2J'`
- `clear` just prints these escape sequences; `clear | xxd` proves it.

### `[ -t FD ]` / `isatty`
- True if a file descriptor is a terminal.
- `[ -t 0 ]` stdin · `[ -t 1 ]` stdout · `[ -t 2 ]` stderr.
- Piped output is not a terminal, so `ls` switches to one-per-line and drops color.
- Example:
```bash
if [ -t 1 ]; then
  echo "stdout is a tty"
fi
```
- `ls -1` forces one-per-line; `ls --color=always` forces color.
- Portable pattern: set color variables only when `[ -t 1 ]`, otherwise empty.

### `xxd` / `hexdump` / `od` (external)
- Inspect raw bytes, escapes, and line endings.
- Example: `echo hello | xxd` (shows `0a` newline)
- Example: `printf '%b' '\x1b' | xxd` · `od -c file`

---

## 28. Interactive shell

### `~/.bashrc`
- Sourced for every interactive Bash shell; put aliases, prompt, and options here.
- Guard non-interactive shells:
```bash
[[ -z $PS1 ]] && return
```
- Example: `vim ~/.bashrc` · `source ~/.bashrc`

### Aliases in practice
- `alias ll='ls -lha'` · `alias ..='cd ..'` · `alias l=ls`
- Feature-detect before aliasing:
  `ls --color=auto >/dev/null 2>&1 && alias ls='ls --color=auto'`
- `unalias ll` removes one; `command ls` or `\ls` bypasses it.

### Shell options for interactive use
- `set -o cdspell` — correct small `cd` typos.
- `set -o dirspell` — correct directory-name typos.
- `set -o autocd` — type a directory name to `cd` into it.
- `set -o extglob` — extended globbing.
- These are interactive-only; do not put them in scripts.

### `PS1` prompt
- `\u` user · `\h` short host · `\H` full host · `\w` cwd · `\$` `$`/`#` · `\j` job count · `\t`/`\T`/`\@` time · `\l` terminal.
- Wrap non-printing escape sequences in `\[ \]` or line wrapping breaks.
- Example: `PS1='\[\e[1;34m\]\u@\h\[\e[0m\] \$ '`
- `PS2` is the continuation prompt; `PS4` is the `set -x` debug prefix.

### `PROMPT_COMMAND`
- Code run before every prompt is displayed.
- Example: set the terminal title:
```bash
prompt_command() {
  printf '\e]0;%s\a' "$PWD"
}
PROMPT_COMMAND=prompt_command
```
- `unset PROMPT_COMMAND` stops it.

### History expansion
- `!!` rerun the last command · `!$` last argument of the previous command · `!2396` rerun history entry 2396.
- `set -H` enables history expansion (default in interactive shells); `set +H` disables it.
- Disabling helps when `!` appears in regex/extglob and triggers "event not found".
- Example: `vim !$` · `sudo !!`

### Readline search
- `Ctrl-R` reverse incremental search; press again for the next older match.
- `Ctrl-P` / `Ctrl-N` previous/next history (same as Up/Down).
- `Ctrl-G` or `Ctrl-C` leaves search.

### Colored output tools
- `diff` with `colordiff`; `rg --passthru` for highlighted grep-like output.
- `LESS_TERMCAP_*` variables colorize man pages.
- `xdg-open` opens files with the desktop default app (Linux); often aliased to `open`.

---

## 29. Common pitfalls

- **`for f in $(ls)`** — breaks on spaces/newlines. Use `for f in ./dir/*` or `find -print0`.
- **`ls | wc -l`** — counts newlines; a filename containing `\n` inflates the count.
- **`mv a b` where `b` exists** — silently overwrites `b`. No prompt, no undo.
- **`rm *`** — deletes everything in the current directory, including files you forgot about.
- **Unquoted variables** — word splitting and globbing surprise you. Quote: `"$var"`.
- **`[ $x = y ]` with empty `$x`** — becomes `[ = y ]` and errors. Quote: `[ "$x" = y ]`.
- **`[[ 10 > 9 ]]`** — string comparison, false. Use `(( 10 > 9 ))` or `-gt`.
- **`{1..$max}`** — variables do not expand inside brace ranges. Use `for ((...))`.
- **`cat file | while read ...`** — the loop runs in a subshell; counters are lost. Use `< file`.
- **`((i++))` under `set -e`** — returns 1 when the old value is 0 and aborts the script.
- **`alias` with `$1`** — aliases do not take arguments the way functions do.
- **`$(...)` runs in a subshell** — assignments inside do not persist (unless using Bash 5.3 `${ cmd; }`).
- **`2>&1 >/dev/null`** — wrong order; use `>/dev/null 2>&1` to discard both.
- **`echo "$data"` with a leading `-`** — may be parsed as an option; use `printf '%s\n' "$data"`.
- **`printf "$user_input"`** — format-string injection; use `printf '%s' "$user_input"`.
- **`chmod +x` on a script with no shebang** — may run under the wrong interpreter.
- **Filenames with newlines** — always use `-print0` + `xargs -0` or `"$file"`.

### Fork bomb (esoteric syntax, for understanding only)
- `:(){ :|:& };:` — defines `:`, calls it in a pipeline with itself, backgrounds it, then invokes it.
- Unminified: `myfunc(){ myfunc | myfunc & }; myfunc`
- `:` is the null command; `|` pipes; `&` backgrounds; `;` separates.
- ⚠️ Do not run this. It exhausts process limits and can lock up a machine.
- Mitigations: `ulimit -u`, container/jail limits; recovery may require reboot/OOM killer.

---

## 30. Quick-reference cheat sheet

| Command | Purpose | Example |
|---|---|---|
| `echo` | print arguments | `echo "hello $USER"` |
| `printf` | formatted output | `printf '%s\n' a b` |
| `pwd` | print working directory | `pwd` |
| `ls` | list files | `ls -lah` |
| `cd` | change directory | `cd /tmp` |
| `touch` | create/update file | `touch a.txt` |
| `rm` | delete | `rm -i file` |
| `mv` | move/rename | `mv a b` |
| `cp` | copy | `cp a b` |
| `mkdir` | make directory | `mkdir -p a/b` |
| `clear` | clear screen | `clear` |
| `history` | command history | `history` |
| `cat` | print file | `cat file` |
| `grep` | search lines | `grep -i pattern file` |
| `less` | pager | `less file` |
| `more` | older pager | `more file` |
| `man` | manual page | `man ls` |
| `help` | Bash builtin help | `help read` |
| `which` | external command path | `which ls` |
| `type` | classify a name | `type -a ls` |
| `compgen` | list completions/builtins | `compgen -b` |
| `file` | identify file type | `file script` |
| `alias` | command shortcut | `alias ll='ls -lha'` |
| `unalias` | remove alias | `unalias ll` |
| `command` | bypass alias/function | `command ls` |
| `export` | environment variable | `export EDITOR=vim` |
| `unset` | remove variable/function | `unset foo` |
| `declare` | variable attributes | `declare -A map` |
| `eval` | re-parse and execute a string | `eval "$cmd"` |
| `read` | read input | `read -r line` |
| `yes` | repeat a string | `yes \| ./install.sh` |
| `shift` | drop first argument | `shift` |
| `source` / `.` | run in current shell | `source lib.sh` |
| `local` | function-scoped variable | `local x=1` |
| `return` | function status | `return 0` |
| `exit` | exit script/shell | `exit 1` |
| `true` / `false` | success/failure | `if true; then ...; fi` |
| `:` | no-op | `:` |
| `test` / `[` / `[[` | conditions | `[[ -f file ]]` |
| `case` | pattern dispatch | `case $x in a) ... ;; esac` |
| `for` | loop over list | `for x in {1..5}; do ...; done` |
| `while` | loop while true | `while read -r l; do ...; done < f` |
| `until` | loop until true | `until [[ -f f ]]; do sleep 1; done` |
| `continue` | next iteration | `[[ $f == *.tmp ]] && continue` |
| `break` | exit loop | `break` |
| `sleep` | pause | `sleep 1` |
| `seq` | number sequence | `seq 1 2 10` |
| `time` | time a command | `time ls` |
| `trap` | run code on signal/exit | `trap cleanup EXIT` |
| `jobs` | list jobs | `jobs` |
| `bg` / `fg` | background/foreground job | `fg %1` |
| `kill` | send signal | `kill %1` |
| `exec` | replace shell / open FD | `exec bash` |
| `mkfifo` | named pipe | `mkfifo pipe` |
| `chmod` | change permissions | `chmod +x script` |
| `bash` | run script / checks | `bash -n script` |
| `shellcheck` | static analysis | `shellcheck script` |
| `tr` | translate characters | `tr ':' '\n'` |
| `cut` | extract fields | `cut -d, -f1 file` |
| `sed` | stream edit | `sed 's/a/b/' file` |
| `awk` | field processing | `awk -F: '{print $1}' file` |
| `sort` | sort lines | `sort file` |
| `uniq` | dedupe adjacent lines | `sort f \| uniq -c` |
| `wc` | count lines/words/bytes | `wc -l file` |
| `find` | find files | `find . -name '*.txt'` |
| `xargs` | build command lines | `find . -print0 \| xargs -0 rm` |
| `nl` | number lines | `nl file` |
| `basename` | strip directory | `basename /a/b.txt` |
| `dirname` | strip filename | `dirname /a/b.txt` |
| `diff` | compare files | `diff a b` |
| `mapfile` / `readarray` | file → array | `mapfile -t arr < f` |
| `date` | date/time | `date +%F` |
| `printf` date | Bash date formatting | `printf '%(%F)T\n' -1` |
| `tput` | terminal capabilities | `tput bold` |
| `reset` | reset a broken terminal | `reset` |
| `xxd` | hex dump | `xxd file` |
| `curl` | fetch URL | `curl -s URL` |
| `ssh` | remote login | `ssh host` |
| `sudo` | elevated command | `sudo whoami` |
| `htop` | process viewer | `htop` |
| `vim` / `nvim` | editor | `vim file` |
| `bat` | highlighted cat | `bat file` |
| `rg` | ripgrep | `rg pattern` |

---

## 31. Keyboard shortcuts

### Shell / Readline (Emacs mode)
| Key | Action |
|---|---|
| `Tab` | complete; twice lists completions |
| `Ctrl-A` | beginning of line |
| `Ctrl-E` | end of line |
| `Ctrl-B` / `Ctrl-F` | back / forward one character |
| `Alt-B` / `Alt-F` | back / forward one word |
| `Alt-T` | transpose two words |
| `Ctrl-T` | transpose two characters |
| `Ctrl-W` | delete previous word |
| `Alt-Backspace` | delete previous word (smaller boundary) |
| `Ctrl-U` | delete from cursor to start of line |
| `Ctrl-K` | delete from cursor to end of line |
| `Ctrl-C` | cancel current line/command |
| `Ctrl-D` | EOF / exit shell |
| `Ctrl-L` | clear screen |
| `Ctrl-R` | reverse history search |
| `Ctrl-P` / `Ctrl-N` | previous / next history |
| `Up` / `Down` | history navigation |
| `Ctrl-Z` | suspend foreground job |

### `less`
| Key | Action |
|---|---|
| `j` / `k` | down / up |
| `PageDown` / `PageUp` | page down / up |
| `/pattern` | search forward |
| `n` / `N` | next / previous match |
| `q` | quit |

### Vim
| Key | Action |
|---|---|
| `i` | insert mode |
| `Esc` | normal mode |
| `h j k l` | move |
| `dd` | delete line |
| `yy` / `y` | yank line |
| `p` | paste |
| `o` / `O` | new line below / above |
| `u` | undo |
| `.` | repeat last change |
| `V` + `d` | visual-line delete |
| `Ctrl-A` | increment number |
| `J` | join lines |
| `:w` / `:q` / `:wq` | write / quit / write+quit |

---

*Based on the Bash Scripting Course transcript. Examples assume Bash 4+ unless noted; some features (`mapfile`, `declare -A`, `${var^^}`) require Bash 4, and `EPOCHSECONDS`, `${ cmd; }`, and `source -p` require newer Bash versions.*
