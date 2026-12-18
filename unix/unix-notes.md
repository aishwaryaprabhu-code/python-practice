# Unix Notes

## What is Unix?
Unix is a family of operating systems from the 1970s. **Linux** is a free system built on Unix ideas. You control them by typing commands in a **terminal**, and a **shell** (like bash) reads and runs them.

**Where it is used:** servers and the cloud, AI training machines, Google Colab and GitHub Codespaces, Android (Linux kernel), macOS, and developer tools like Git and Docker.

**Why I learn it:** in AI and research, I will run scripts, move datasets and install packages on remote Linux machines, where only the terminal is available.

## Day 1: Moving around (Dec 11)

| Command | What it does |
|---|---|
| `pwd` | print working directory: where I am now |
| `ls` | list files and folders here |
| `ls -a` | also show hidden files (names start with a dot) |
| `ls -l` | long list: size, date, permissions |
| `cd folder` | go into a folder |
| `cd ..` | go up one folder |
| `cd ~` | go to my home folder |
| `cd /` | go to the root (top) folder |
| `cd -` | go back to the last folder |
| `clear` | clean the screen |

- **Absolute path** starts with `/` (like `/workspaces/dsa-java`). **Relative path** starts from where I am (like `Leetcode`).
- **Tab** auto-completes a name. The **up arrow** repeats the last command.
------------------------------------------------------------------------------------
## Day 2: Files and folders (Dec 12)

| Command | What it does |
|---|---|
| `mkdir name` | make a folder |
| `mkdir -p a/b/c` | make nested folders in one command |
| `touch file` | create an empty file |
| `echo "text" > file` | write text into a file (replaces what was there) |
| `echo "text" >> file` | add text to the end of a file |
| `cat file` | show what is in a file |
| `cp a b` | copy a file |
| `cp -r dir1 dir2` | copy a whole folder |
| `mv a b` | move a file, or rename it |
| `rm file` | delete a file |
| `rm -r dir` | delete a folder and everything inside it |
| `rmdir dir` | delete an empty folder |
| `ls -R` | list everything, including inside folders |
| `*` | wildcard: `ls *.txt` lists every .txt file |

## Rules I must remember
1. `rm` has **no undo**. Check the name and use `pwd` first.
2. `cp` and `mv` **overwrite silently** if the destination exists. Add `-i` to be asked first.
3. `mv` moves if the destination is a folder, and renames if it is a new name.
4. Never run `rm -rf /` or `rm -rf *` unless I am completely sure where I am.

## Practice I did
```
mkdir unix-practice
cd unix-practice
mkdir notes projects
touch notes/a.txt
echo "hello unix" > notes/a.txt
cat notes/a.txt
cp notes/a.txt notes/a_copy.txt
mv notes/a_copy.txt projects/report.txt
ls -R
```

## My own examples
- ## My own examples
**Making a study folder (Dec 12)**
```
mkdir -p study/python study/ai
echo "Day 1: variables and types" > study/python/day1.txt
cp study/python/day1.txt study/ai/ai_day1.txt
ls -R study
```
- `mkdir -p` made two folders at once.
- `echo ... >` made a file and wrote into it.
- `cp` copied the file under a new name.
- Mistake I avoided: I used `pwd` before `rm -r`, because `rm` has no undo.

## Next
Reading text (`cat`, `head`, `tail`, `grep`, `wc`), pipes and redirection, permissions, and running Python from the terminal.
--------------------------------------------------------------------------------------
## Day 3: Reading text (Dec 14)

| Command | What it does |
|---|---|
| `cat file` | show the whole file |
| `head -n 3 file` | show the first 3 lines |
| `tail -n 3 file` | show the last 3 lines |
| `wc -l file` | count lines (`-w` words, `-c` characters) |
| `grep word file` | show lines that contain the word |
| `grep -i word file` | ignore capital letters |
| `grep -n word file` | also show line numbers |
| `grep -v word file` | show lines that do not contain it |
| `grep -c word file` | count the matching lines |

**Why I use these:** to peek at, count and search big text and CSV files without opening them.

**Practice I did**
```
printf "apple\nbanana\ncherry\napple pie\nBanana split\ndate\n" > fruits.txt
head -n 2 fruits.txt
tail -n 2 fruits.txt
wc -l fruits.txt
grep -i banana fruits.txt
grep -c apple fruits.txt
```
Results: `apple banana`, `Banana split date`, `6`, `banana` and `Banana split`, `2`.

**My own example (Titanic data):**
```
head -n 3 titanic.csv
wc -l titanic.csv
grep -c female titanic.csv
```

**Next:** pipes `|` and redirection `>` and `>>`.
--------------------------------------------------------------------------
# Day 4: Pipes and redirection (Dec 17)
| Symbol or command | What it does |
|---|---|
| `>` and `>>` | send output to a file (replace, or add) |
| `\|` | feed the output of one command into the next |
| `sort`, `uniq -c` | sort lines, count groups (sort first) |
| `cut -d',' -f2` | take a column from a CSV |

**My own example**
```
touch f.txt
echo 'aa/nbb/ncc/nBB/nAc/ndd' > f.txt
echo 'abc' >> f.txt
sort f.txt | wc -l f.txt
sort f.txt | uniq -c | sort -nr
cut -d',' -f2 f.txt
ls > f.txt

```

 
