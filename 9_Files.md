---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.14.4
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

# 9: Files

## What are files?

From Python's perspective, files are data that is outside of the program's main memory. The PY4E textbook calls it "secondary memory".

Secondary memory is essential, because main memory, which holds all the data you create while your Python program is running, goes away once the program stops.

Secondary memory is a place to have data that is persistent. Sort of like long-term memory in humans.

I like this picture from the [PY4E textbook](https://www.py4e.com/html3/07-files) to illustrate the point:

<img src="https://www.py4e.com/images/arch.svg" height=600 width=800></img>

The middle box is where the Python program "lives".

Sometimes Python needs a way to connect to the outside world: "input and output devices" on the left, "network" (e.g., the internet!) on the right, and "secondary memory" (e.g., the hard drive! files!) on the right.

So far our programs have been self-contained (except for talking to the outside world via `input()` and `print()`).

Now we will talk about how to access and write to files in secondary memory so our data can persist beyond a single Python session/program, and also access data that is... more than we can just write into a single Python file or Jupyter cell.

## The `open()` function, and the file handle object

Python interacts with files using the **file handle** object. The `open()` function, as you might suspect, opens a file handle for a file.

Here is an example. What do you think is in `fhand`?

```{code-cell} ipython3
fhand = open('assets/mbox-email-receipts.txt', 'r')
print(fhand)
```

The main parameters of `open()` are:
1. Path: The *path* to the file you want to connect to
2. Mode: A specification of *how* you want to connect (to read, to write, etc.).

But its return value is *not* the contents of the file! Instead, its output is a **file handle** object: `io.TextIOWrapper`.

I like this picture from the PY4E textbook:

<img src="https://www.py4e.com/images/handle.svg" height=800 width=600></img>

What kind of thing is it? What does it allow us to do?

Just like lists have methods like `.append()`, strings have methods like `.upper()` and `.split()`, and dictionaries have methods like `.update()` and `.get()`, file handle objects have key methods that enable us to work with the actual file:
- read the contents of the file (with `.read()` or `.readlines()`)
- write to the file (with `.write()` or `.writelines()`)

So, in the example above, I've opened a file handle for the mbox-email-receipts.txt file, in the reading mode (`r`), which enables me to use `.read()` to read the contents of the file.

We'll return to the concepts of mode and operations in a bit. First, we need to understand how to direct Python to a file so we can actually open a file handle to it!

## File paths

File paths are a way of giving Python directions to the file's location.

In the example above, the file path was `'assets/mbox-email-receipts.txt'`

There are two parts to a file path:
1. The filename itself.
2. The path/directions to the folder it's in "from where you are"

The filename is obvious, but the path/directions part is not. So let's take a closer look.

### Path, aka directions to a folder

Think of a file path like giving directions to a room in a building. To write a path, you need to know:
1. *Where you are* (your program's **current working directory**)
2. *Where the file is* (the target folder)
3. *How to get there* (the path connecting them)

The building blocks of a path are:
- Folder names: the names of directories you need to go through
- `/`: a separator between folder names (and between the last folder and the filename). Think of it as "go into..."
- `..`: means "go up one level" (to the parent folder). You only need this when the file is *outside* of your current directory, for example in a sibling folder or a parent folder.

For example, in our earlier path `'assets/mbox-email-receipts.txt'`:
- `assets` is the folder name
- `/` separates the folder from the filename
- `mbox-email-receipts.txt` is the file

This path works because the `assets` folder is inside our current working directory. We can verify this using the `os` library:

```{code-cell} ipython3
import os # get all the data and functions from the os library

cwd = os.getcwd() # show me where I am on the hard drive
current_view = os.listdir() # list all the names of things I can immediately see in my current location

print(f"You are currently in {cwd}\n")
print(f"Here are all the things you can see:")
for thingname in current_view:
    print(thingname)
```

#### When would you need `..`?

Imagine your files are organized like this:

```
my_project/
├── code/
│   ├── analysis.py      ← your program is here
│   └── inputs/
│       └── rawdata.csv
├── outputs/
│   └── results.csv
└── README.md
```

If your program `analysis.py` is running inside the `code/` folder, you can read `rawdata.csv` with the filepath `"inputs/rawdata.csv"` (which basically says "look for the `inputs` folder, then go inside and look for the file with the name `rawdata.csv`"). But you can't do that with the file `results.csv`, because it is *not* in a subfolder. It's in a *sibling* folder called `outputs/`. To reach it, you need to first go **up** one level (from `code/` to `my_project/`), *then* **down** into `outputs/`, and after you are in that folder, look for the file with the name `results.csv`:

```python
# from inside code/, go up one level (..), then into outputs/
fpath = "../outputs/results.csv"
```

You can read `..` as "go to the parent folder." Here's how the path breaks down:
- `..`: go up from `code/` to `my_project/`
- `/outputs`: go into the `outputs/` folder
- `/results.csv`: that's the file

If you wanted to reach `README.md` (which is one level up, not in any subfolder):

```python
# just go up one level
fpath = "../README.md"
```

You can even chain `..` to go up multiple levels: `../../some_file.txt` goes up two levels. But if you find yourself doing that, it's often a sign that you should reorganize your files!

### Relative vs. absolute file paths

So far we have been discussing **relative** file paths: paths that describe how to locate a file *relative to your program's current working directory*.

It is also possible to specify **absolute** file paths: the full location of a file from the root of your filesystem, like `/Users/joel/Documents/data.csv` on Mac or `C:\Users\joel\Documents\data.csv` on Windows.

Absolute paths are almost never a good idea for code you plan to share or submit. If you use an absolute path, your program will break on anyone else's computer, because their filesystem will have different usernames, folder structures, and locations.

For this reason, in this class, we want you to practice writing **relative** file paths for all of your programs that deal with files.

### A practical note: "where am I?" depends on your setup

There's one wrinkle with relative paths that trips up a lot of beginners: **your current working directory depends on how you run your script**, not where the script file lives.

For example, if your script `analysis.py` is in `project1/code/`, you might expect that `open("notes.txt")` opens a file in the same folder. And it will, *if* Python's working directory is `project1/code/`. But some editors (like VS Code) run your script from the **top-level folder you opened in the editor**, not from the script's own folder. So if you opened the `school/` folder in VS Code, the working directory might be `school/`, and `open("notes.txt")` would look for `notes.txt` in `school/`, instead of in `project1/code/`.

#### The simplification we use in this class

To avoid this confusion, in assignments that read or write data files (the Files PCE and Project 3), we include a small "hotfix" at the top of your Python files:

```python
import os
os.chdir(os.path.dirname(os.path.abspath(__file__)))
```

This tells Python: **"change the working directory to whatever folder this script is in."** With this line in place, relative paths like `"notes.txt"` and `"Subfile/data.csv"` always work as you'd expect: relative to the script itself.

You'll see it with a `DO NOT MODIFY` comment around it. Just leave it there and write your paths relative to the script's location. I'll also include it in any practice files I share in class, and recommend that you put it in your own practice files as well while you're getting comfortable with the idea of relative paths. To simplify things in VSCode for practice purposes, you can also enable the following setting in the Python extension (that lets you run Python files in VSCode):

1. **Open Settings**: Press Ctrl+, (Windows/Linux) or Cmd+, (macOS).
2. **Search**: Type python.terminal.executeInFileDir (or search for "Python Terminal").
3. **Enable**: Check the box for "Python > Terminal: Execute In File Dir". This ensures the terminal changes its directory to the file's folder before executing your code.

#### What about "real" projects?

In professional settings, programs are often run from the **top-level project directory** (the *root* of the repository). In that case, all paths are relative to the project root, not to any individual script. 

For example, consider our example above again:

```
my_project/
├── code/
│   ├── analysis.py      ← your program is here
│   └── inputs/
│       └── rawdata.csv
├── outputs/
│   └── results.csv
└── README.md
```

a script in `code/analysis.py` might open a file in a sibling folder with the path `outputs/results.csv` (no `..` operator!) and succeed *if* the program is run from the project root (`my_project`) where both `code/` and `outputs/` are visible.

The core intuition of relative paths is the same as in our program/script-centric opening examples: you're still describing "how to get from some starting point to where the file is." The only thing that changes is your starting point: **the script's folder** (what we use in this class) vs. **the project root** (common in professional practice). 

Running programs in this way (from the project root) is helpful especially when (like in our PCEs), functions within `.py` (or other files) are *imported* and used in other files, which may be in a different location. This is one reason why, for example, VSCode's Python defaults to running scripts from the "currently open folder" (which often in practice will be the project root - i.e., the option `Terminal: Execute in File Dir` is disabled by default; when you get to professional practice, you'll probably want to go back to disabling this setting). 

### Practice: tracing file paths

Most path bugs come from a handful of mistakes: a missing `..`, mixing up absolute and relative paths, skipping a folder, and misspelling a name. For each question, trace the path one step at a time and predict what happens. Watch out: a wrong path doesn't always give you an error! Sometimes it quietly opens (or creates) a *different* file.

Use this folder structure for all questions:

```
bakery/
├── prices.csv
├── recipes/
│   ├── cookies.txt
│   └── holiday/
│       └── cookies.txt
├── sales/
│   ├── march/
│   │   └── orders.csv
│   └── april/
│       ├── orders.csv
│       └── summary.py        ← program 1
└── scripts/
    ├── menu.py               ← program 2
    ├── prices.csv
    └── order_logs/
        └── today.txt
```

Each question tells you which program the code is in. Assume Python is running from that program's folder (like with the hotfix above).

A few questions use `open(fpath, "w")`, which opens a file for *writing*. We'll cover it properly below. For now, all you need to know is that if the file doesn't exist yet, `"w"` mode creates it.

#### Path trace 1

In `summary.py`, Maya wants to open the main price list, `bakery/prices.csv`.

```python
fhand = open("../prices.csv")
```

- A) It opens `bakery/prices.csv`
- B) It opens `scripts/prices.csv`
- C) `FileNotFoundError`, because `..` can only take you up one folder, and `prices.csv` is two folders up
- D) `FileNotFoundError`, because `..` takes you from `april/` up to `sales/`, and there's no `prices.csv` in `sales/`

````{admonition} Answer:
:class: toggle

**D) `FileNotFoundError`, because `..` takes you from `april/` up to `sales/`, and there's no `prices.csv` in `sales/`**

Each `..` goes up *one* level. From `april/`, one `..` takes you to `sales/`, which is still one level below where `prices.csv` is. The fix is `"../../prices.csv"`: up to `sales/`, up again to `bakery/`, and there's the file.

C gets the error right but for the wrong reason: you *can* chain `..` to go up more than one level. Maya just didn't chain enough of them.
````

#### Path trace 2

In `summary.py`, Maya wants the *holiday* cookie recipe.

```python
fhand = open("../../recipes/cookies.txt")
```

- A) It opens `recipes/holiday/cookies.txt`
- B) It opens `recipes/cookies.txt` (the regular recipe)
- C) `FileNotFoundError`, because the path is missing `holiday/`
- D) `FileNotFoundError`, because there are too many `..`

````{admonition} Answer:
:class: toggle

**B) It opens `recipes/cookies.txt` (the regular recipe)**

Up to `sales/`, up to `bakery/`, into `recipes/`, and there's a file called `cookies.txt` right there. So Python opens it! Python doesn't know you meant the holiday one: it just follows the directions you gave it.

The path *is* missing a step (`holiday/`), but that doesn't cause an error here, because a different file with the same name happens to be at the end of the shorter path. This is the sneakiest kind of path bug: no error message, just the wrong data. The fix is `"../../recipes/holiday/cookies.txt"`.
````

#### Path trace 3

This code is in `menu.py`. Maya keeps the `bakery/` folder on their laptop at `/Users/maya/Desktop/bakery/`, and writes:

```python
fhand = open("/Users/maya/Desktop/bakery/prices.csv")
```

It works on Maya's laptop. Then Maya's teammate Sam downloads the whole `bakery/` folder to `/Users/sam/Documents/bakery/` and runs `menu.py` there. What happens on Sam's laptop?

- A) It opens Sam's copy of `bakery/prices.csv`, because Python finds the `bakery/` folder wherever it is
- B) `FileNotFoundError`, because absolute paths aren't allowed in Python
- C) `FileNotFoundError`, because there's no `/Users/maya/` folder on Sam's laptop
- D) It opens `scripts/prices.csv`, because that's the `prices.csv` in the same folder as `menu.py`

````{admonition} Answer:
:class: toggle

**C) `FileNotFoundError`, because there's no `/Users/maya/` folder on Sam's laptop**

The path starts with `/`, so it's an **absolute** path: it starts from the very top of the computer, *not* from where the program is. Python looks for a folder called `Users`, then `maya` inside it, and on Sam's laptop there's no `maya`, so the lookup fails right there.

B gets the error right but for the wrong reason: absolute paths are allowed, and the code worked fine on Maya's laptop! They just point to one spot on one computer. The relative path `"../prices.csv"` works on both laptops, because it only describes how to get from `scripts/` to the file.
````

#### Path trace 4

In `menu.py`:

```python
fhand = open("order-logs/today.txt")
```

Python gives this error:

```
FileNotFoundError: [Errno 2] No such file or directory: 'order-logs/today.txt'
```

Which change fixes it?

- A) `"order_logs/today.txt"`
- B) `"../order-logs/today.txt"`
- C) `"scripts/order-logs/today.txt"`
- D) `"/order-logs/today.txt"`

````{admonition} Answer:
:class: toggle

**A) `"order_logs/today.txt"`**

The folder is `order_logs` with an underscore, not `order-logs` with a hyphen. Compare the path in the error message against the folder structure one character at a time, and the mismatch jumps out. Remember how literal Python is: to Python, `-` and `_` are completely different characters.

The other options all change the *directions* but keep the misspelled name, so none of them can work. B is a common reflex ("path error? add a `..`!"), but `order_logs/` is already right inside `scripts/`, so there's no need to go up.
````

#### Path trace 5

In `summary.py`, Maya wants the *March* orders.

```python
fhand = open("orders.csv")
```

- A) It opens `march/orders.csv`
- B) `FileNotFoundError`, because there are two files called `orders.csv` and Python doesn't know which one to pick
- C) It opens `april/orders.csv`
- D) `FileNotFoundError`, because the path doesn't include a folder name

````{admonition} Answer:
:class: toggle

**C) It opens `april/orders.csv`**

A path with no folders and no `..` means "look right here, in the folder I'm running from." Python is running from `april/`, and there's an `orders.csv` right there, so that's what it opens. Python never even looks in `march/`. It doesn't search your computer for files with that name, so it can't get "confused" by two of them (B).

Again, no error: Maya would get April's numbers and might not notice. The fix is `"../march/orders.csv"`: up to `sales/`, then into `march/`.
````

#### Path trace 6

In `menu.py`, Maya wants the March orders.

```python
fhand = open("../march/orders.csv")
```

- A) `FileNotFoundError`, because from `scripts/`, `..` takes you to `bakery/`, and there's no `march/` folder in `bakery/`
- B) It opens `march/orders.csv`
- C) `FileNotFoundError`, because it needs two `..` instead of one
- D) It opens `april/orders.csv`, because that's the closest `orders.csv`

````{admonition} Answer:
:class: toggle

**A) `FileNotFoundError`, because from `scripts/`, `..` takes you to `bakery/`, and there's no `march/` folder in `bakery/`**

The `..` is right: you do need to go up one level to `bakery/`. But then the path skips a step: `march/` is inside `sales/`, not directly inside `bakery/`. The fix is `"../sales/march/orders.csv"`.

C has the right outcome but the wrong reason: adding another `..` would take you *above* `bakery/`, which makes things worse.
````

#### Path trace 7

In `menu.py`, Maya thinks of `bakery/` as "the top," so they start the path with `/`:

```python
fhand = open("/sales/march/orders.csv")
```

Python gives this error:

```
FileNotFoundError: [Errno 2] No such file or directory: '/sales/march/orders.csv'
```

Which change fixes it?

- A) `"sales/march/orders.csv"`
- B) `"bakery/sales/march/orders.csv"`
- C) `"/bakery/sales/march/orders.csv"`
- D) `"../sales/march/orders.csv"`

````{admonition} Answer:
:class: toggle

**D) `"../sales/march/orders.csv"`**

A path that starts with `/` is an **absolute** path: `/` means the very top of the *whole computer*, not the top of your project. So Python went looking for a `sales/` folder at the top of the hard drive. Starting a path with `/` by accident is easy to do, and it quietly turns your relative path into an absolute one.

A is halfway there: dropping the `/` makes the path relative again, but relative to `scripts/`, and there's no `sales/` folder inside `scripts/`. You still need the `..` to go up to `bakery/` first. B has the same problem (no `bakery/` inside `scripts/`), and C is absolute again.
````

#### Path trace 8

In `menu.py`, Maya wants to write a new version of `today.txt`:

```python
fhand = open("order_log/today.txt", "w")
```

- A) It creates `today.txt` inside `order_logs/`, because that's the closest matching folder
- B) It creates a new folder called `order_log/`, with `today.txt` inside it
- C) `FileNotFoundError`, because `"w"` mode can create a new *file* but not a new *folder*
- D) `FileNotFoundError`, because `"w"` mode can only open files that already exist

````{admonition} Answer:
:class: toggle

**C) `FileNotFoundError`, because `"w"` mode can create a new *file* but not a new *folder***

The folder name is misspelled: `order_log` instead of `order_logs`. Python doesn't guess what you meant (A). `"w"` mode will happily create `today.txt` if it doesn't exist, but only inside a folder that *does* exist. There's no `order_log/` folder, so Python stops with an error.

D gets the error right but for the wrong reason: `"w"` mode can absolutely create files that don't exist yet. It's the missing *folder* that's the problem.
````

#### Path trace 9

In `summary.py`, Maya wants to write a new version of `scripts/order_logs/today.txt`:

```python
fhand = open("../../scripts/today.txt", "w")
```

- A) It overwrites `scripts/order_logs/today.txt`
- B) It creates a *new* file `scripts/today.txt`. `order_logs/today.txt` doesn't change
- C) `FileNotFoundError`, because there's no `today.txt` in `scripts/`
- D) `FileNotFoundError`, because the path is missing `order_logs/`

````{admonition} Answer:
:class: toggle

**B) It creates a *new* file `scripts/today.txt`. `order_logs/today.txt` doesn't change**

Up to `sales/`, up to `bakery/`, into `scripts/`. That folder exists, so `"w"` mode creates a brand-new `today.txt` right there. No error at all!

Compare this to trace 8: there, the folder didn't exist, so Python gave an error. Here, the folder exists, so Python makes the file in the wrong place. This is... probably not what Maya wanted! It's also harder to catch: the program runs fine, and the real `today.txt` just never gets updated. The fix is `"../../scripts/order_logs/today.txt"`.
````

#### Path trace 10

In `summary.py`, Maya wants the holiday cookie recipe:

```python
fhand = open("../../recipes/holiday/cookie.txt")
```

- A) It opens `recipes/holiday/cookies.txt`, because that's the closest match to the name
- B) `FileNotFoundError`, because the file is `cookies.txt` (with an `s`), and the name has to match exactly
- C) It opens `recipes/cookies.txt`
- D) `FileNotFoundError`, because there should be three `..` instead of two

````{admonition} Answer:
:class: toggle

**B) `FileNotFoundError`, because the file is `cookies.txt` (with an `s`), and the name has to match exactly**

The directions are right: up to `sales/`, up to `bakery/`, into `recipes/`, into `holiday/`. But there's no file called `cookie.txt` in there. Python doesn't look for the "closest" name (A): one missing letter is enough to make it a completely different name. The fix is `"../../recipes/holiday/cookies.txt"`.

D gets the error right but for the wrong reason: two `..` is the right number of steps up from `april/`.
````

#### Path trace 11

In `menu.py`, Maya used an absolute path to write the day's orders:

```python
fhand = open("/Users/maya/Desktop/bakery/scripts/order_logs/today.txt", "w")
```

Maya makes a backup: they *copy* the whole `bakery/` folder to `/Users/maya/Documents/bakery/`. From then on, they work on and run the copy in `Documents/`. When the `Documents/` copy of `menu.py` runs this line, where does the writing go?

- A) Into the `Documents/` copy of `today.txt`, because that's the copy of `menu.py` that's running
- B) Into both copies of `today.txt`
- C) `FileNotFoundError`, because the path doesn't match where `menu.py` is now
- D) Into the `Desktop/` copy of `today.txt`

````{admonition} Answer:
:class: toggle

**D) Into the `Desktop/` copy of `today.txt`**

An absolute path always points to the same spot on the computer, no matter where the program is running from. The `Desktop/` copy still exists, so Python happily writes there. Meanwhile, the `Documents/` copy of `today.txt` (the one Maya is looking at) never changes.

Relative paths move *with* your project folder, and absolute paths don't. This is the same reason absolute paths broke on Sam's laptop in trace 3, except here there's no error to warn you.
````

#### Path trace 12

In `menu.py`:

```python
fhand = open("recipes/cookies.txt")
```

Python gives this error:

```
FileNotFoundError: [Errno 2] No such file or directory: 'recipes/cookies.txt'
```

Which change fixes it?

- A) `"../recipes/cookies.txt"`
- B) `"../../recipes/cookies.txt"`
- C) `"bakery/recipes/cookies.txt"`
- D) `"/recipes/cookies.txt"`

````{admonition} Answer:
:class: toggle

**A) `"../recipes/cookies.txt"`**

`recipes/` isn't inside `scripts/`: it's a *sibling* of `scripts/`, so you go up one level to `bakery/` first, then down into `recipes/`.

B goes up one level too many (above `bakery/`). C would only work if Python were running from the folder *above* `bakery/`, since from `scripts/` you can't "see" `bakery/` by name. D starts with `/`, which makes it an absolute path from the top of the computer (see trace 7).
````

## Working with files

The second parameter of `open()` specifies the **mode**: what you intend to do with the file. Think of it as a permission system: you can only do operations that match the mode you opened with. Let's look at each mode together with the operations it enables.


### Reading files (mode `'r'`)

To read a file, open it with `'r'` (or leave the mode out entirely, since `'r'` is the default).

```{code-cell} ipython3
path = "assets/"
fname = "mbox-email-receipts.txt"
fpath = f"{path}{fname}"

# open in read mode
fhand = open(fpath, 'r')
```

Once you have a file handle open for reading, there are two main ways to get the contents:

**`.read()`** reads the whole file as a single `string`:

```{code-cell} ipython3
fhand = open(fpath, 'r')
content_s = fhand.read()
content_s
```

**`.readlines()`** reads the whole file as a `list` of strings (one per line):

```{code-cell} ipython3
fhand = open(fpath, 'r')
content_list = fhand.readlines()
content_list
```

In both cases, you end up with strings. You can then parse them to do what you want. For example, you can split the single string on `"\n"` to get individual lines:

```{code-cell} ipython3
content_s.split("\n")
```

#### Iterating through a file line by line

You can also loop directly over a file handle, which gives you one line at a time, just like iterating over a list. This is handy when you want to process each line without loading the entire file into memory.

```{code-cell} ipython3
thursday_records = []
fhand = open(fpath, 'r')
for line in fhand:
    if 'Thu' in line:
        thursday_records.append(line)

thursday_records
```

#### Chaining open + read

Since `open()` returns a file object, you can chain `.read()` or `.readlines()` directly onto it, with no need for an intermediate variable:

```{code-cell} ipython3
fstring = open("assets/newfile2.txt", "r").read()
fstring
```

This is the same **chaining** concept from strings: each expression produces a result, and you can immediately call a method on that result. `open(...)` produces a file object → `.read()` is called on it → returns a string.

In future classes you will learn how the `pandas` library connects to files to cover common parsing situations (e.g., I have a spreadsheet, I want to go straight into a `dataframe` for analysis). The concepts of accessing files will still apply.

### Writing files (mode `'w'`)

To write to a file, open it with `'w'`. This gives you access to the `.write()` method. Think of it as similar to `print()`, except it writes to a file instead of the screen.

```{code-cell} ipython3
path = "assets/"
fname = "newfile.txt"
fpath = f"{path}{fname}"

fhand = open(fpath, 'w')
fhand.write("Hello world, my programming friends!")
fhand.close()
```

A few important things to know about `'w'` mode:

*It creates the file if it doesn't exist.* You don't need to create the file beforehand: Python will make it for you.

```{code-cell} ipython3
path = "assets/"
fname = "newfile-from-class.txt"
fpath = f"{path}{fname}"

fhand = open(fpath, 'w')
fhand.write("This is a new file from class!")
fhand.close()
```

*It overwrites the file if it already exists!* Be careful: opening in `'w'` mode erases the previous contents.

```{code-cell} ipython3
path = "assets/"
fname = "newfile.txt"
fpath = f"{path}{fname}"

fhand = open(fpath, 'w')
fhand.write("Hello world from INST126!")
fhand.close()
```

*You can write multiple times before closing:*

```{code-cell} ipython3
path = "assets/"
fname = "newfile5.txt"
fpath = f"{path}{fname}"

fhand = open(fpath, 'w')
fhand.write("Hello INST126!")
fhand.write("\n\nAnother line")
fhand.close()
```

*If you opened in read mode, Python won't let you write.* This is a nice safety feature!

```{code-cell} ipython3
:tags: [raises-exception]

fhand = open("assets/newfile.txt", 'r')
fhand.write("This will fail!")
fhand.close()
```

#### Closing files and the `with` pattern

You may be told that you need to `.close()` a file to safely exit the connection. Most of the time in this course, forgetting it won't hurt you, because Python closes the file for you when your program ends. The one place it bites: if you write to a file and then try to read it back *before* closing it, what you wrote may not be in the file yet (see Trace 8 below). It can also matter more in professional settings: https://realpython.com/why-close-file-python/

To avoid worrying about it, you can use the **`with` pattern**, which automatically closes the file when the block finishes:

```{code-cell} ipython3
path = "assets/"
fname = "newfile.txt"
fpath = f"{path}{fname}"

with open(fpath, 'w') as fhand:
    fhand.write("Hello world! Something new")
# file is automatically closed here
```

The `with` pattern works for reading too:

```{code-cell} ipython3
with open("assets/newfile2.txt", 'r') as fhand:
    content = fhand.read()
print(content)
```

### Appending to files (mode `'a'`)

Append mode is a variant of write mode: it lets you add content to the **end** of a file without erasing what's already there.

```{code-cell} ipython3
path = "assets/"
fname = "newfile.txt"
fpath = f"{path}{fname}"

fhand = open(fpath, 'a')
fhand.write("\nMore stuff from INST126!")
fhand.close()
```

This is useful when you want to build up a file over time, like a log file.

### Summary of modes

| Mode | What it does | Creates file? | Overwrites? |
|---|---|---|---|
| `'r'` | Read only (default) | No (error if missing) | No |
| `'w'` | Write (from scratch) | Yes | Yes! |
| `'a'` | Append (add to end) | Yes | No |

There are more advanced modes (e.g., `'rb'` for reading binary files), but `'r'`, `'w'`, and `'a'` cover most of what you'll need.

## Practice: working with files

### Practice: Code Tracing with Files

For each question, predict what happens when the code runs. Use this folder structure for all questions:

```
my_project/
├── app/
│   ├── main.py          ← your program
│   └── config.txt       (contains: "debug=True")
├── data/
│   ├── names.txt        (contains: "Alice\nBob\nCharlie")
│   └── scores.csv       (contains: "Alice,95\nBob,82\nCharlie,91")
└── readme.txt            (contains: "Welcome to my project")
```

Assume Python is running from the `app/` folder (where `main.py` is), and that each trace starts with the files exactly as shown here.

#### Trace 1

```python
fhand = open("config.txt", "r")
content = fhand.read()
print(content)
print(type(content))
```

- A) `debug=True` then `<class 'str'>`
- B) `debug=True` then `<class 'list'>`
- C) `['debug=True']` then `<class 'list'>`
- D) `config.txt` then `<class 'str'>`

````{admonition} Answer:
:class: toggle

**A) `debug=True` then `<class 'str'>`**

`.read()` returns the entire file contents as a single **string**. It doesn't split it into lines or wrap it in a list.
````

#### Trace 2

```python
fhand = open("../data/names.txt", "r")
lines = fhand.readlines()
first = lines[0]
print(len(lines))
```

What does this print, and what is the value of `first`?

- A) `1`, and `first` is `"Alice\nBob\nCharlie"`
- B) `3`, and `first` is `"Alice\n"`
- C) `3`, and `first` is `"Alice"`
- D) `15`, and `first` is `"A"`

````{admonition} Answer:
:class: toggle

**B) `3`, and `first` is `"Alice\n"`**

`.readlines()` returns a **list** of strings, one per line. The file has 3 lines, so `len(lines)` is 3. Each line *includes* the trailing `\n` newline character (except possibly the last line). So `first` is `"Alice\n"`, not `"Alice"`. (If you printed `first`, you'd just see `Alice` and then a blank line, because `print()` turns the `\n` into a line break.)

Note the path: `../data/names.txt` goes up from `app/` to `my_project/`, then into `data/`.
````

#### Trace 3

```python
fhand = open("config.txt", "w")
fhand.write("debug=False")
fhand.close()

fhand = open("config.txt", "r")
print(fhand.read())
```

- A) `debug=True\ndebug=False`
- B) `debug=True`
- C) `debug=False`
- D) Error: can't open the same file twice

````{admonition} Answer:
:class: toggle

**C) `debug=False`**

Opening in `'w'` mode **erases** the previous contents and starts fresh. The original `"debug=True"` is gone. After writing and closing, re-opening in `'r'` mode shows only the new content. If you wanted to keep the original and add to it, you'd use `'a'` (append) mode.
````

#### Trace 4

```python
fhand = open("config.txt", "a")
fhand.write("\nverbose=True")
fhand.close()

fhand = open("config.txt", "r")
print(fhand.read())
```

- A) `verbose=True`
- B) `debug=True`
- C) `debug=True\nverbose=True`
- D) Error: can't append and then read

````{admonition} Answer:
:class: toggle

**C) `debug=True\nverbose=True`**

`'a'` mode **appends** to the end of the file without erasing existing content. So the original `"debug=True"` stays, and `"\nverbose=True"` is added after it. When printed, the `\n` creates a line break, so you'd see:
```python
debug=True
verbose=True
```
````

#### Trace 5

```python
fhand = open("config.txt", "r")
fhand.write("new content")
```

- A) The file now contains `"new content"`
- B) The file is unchanged; the write is silently ignored
- C) `UnsupportedOperation` error
- D) `FileNotFoundError`

````{admonition} Answer:
:class: toggle

**C) `UnsupportedOperation` error**

The file was opened in read mode (`'r'`), so Python won't let you write to it. This is a safety feature: the mode is like a permission system. You'd need `'w'` or `'a'` to write.
````

#### Trace 6

```python
fhand = open("names.txt", "r")
content = fhand.read()
print(content)
```

- A) `Alice\nBob\nCharlie`
- B) `FileNotFoundError`
- C) An empty string `""`
- D) `None`

````{admonition} Answer:
:class: toggle

**B) `FileNotFoundError`**

`names.txt` is in the `data/` folder, not in `app/` where our program runs. The correct path would be `"../data/names.txt"`. Python is very literal: if the path doesn't exactly match where the file is, it crashes.
````

#### Trace 7

```python
fhand = open("../data/scores.csv", "r")
names = []
for line in fhand:
    parts = line.strip().split(",")
    names.append(parts[0])
print(names)
```

- A) `['Alice,95', 'Bob,82', 'Charlie,91']`
- B) `['Alice', 'Bob', 'Charlie']`
- C) `['95', '82', '91']`
- D) `[['Alice', '95'], ['Bob', '82'], ['Charlie', '91']]`

````{admonition} Answer:
:class: toggle

**B) `['Alice', 'Bob', 'Charlie']`**

Each iteration gives one line. `.strip()` removes the trailing `\n`. `.split(",")` splits into `['Alice', '95']` etc. `parts[0]` grabs just the name. This is a common pattern for parsing CSV-like data line by line.
````

#### Trace 8

```python
fhand = open("config.txt", "w")
fhand.write("mode=test")
# forgot to close!
fhand2 = open("config.txt", "r")
content = fhand2.read()
print(len(content))
```

- A) `9`
- B) `0`
- C) `9` or `0` (unpredictable)
- D) Error: file is locked

````{admonition} Answer:
:class: toggle

**B) `0`**

Opening `config.txt` in `'w'` mode empties it right away. But `.write()` doesn't send `"mode=test"` to the file right away: Python holds it in memory (a *buffer*) and only writes it out when the buffer fills up or the file is closed. So when `fhand2` reads the file, it's still empty, and `len(content)` is `0`. This is why closing files (or using `with`) matters!
````

#### Trace 9

```python
with open("../data/names.txt", "r") as f:
    first_line = f.readline()
print(first_line.strip())
print(f.read())
```

- A) `Alice` then `Bob\nCharlie`
- B) `Alice` then `ValueError` (file is closed)
- C) `Alice\n` then `Bob\nCharlie`
- D) `Alice` then an empty string

````{admonition} Answer:
:class: toggle

**B) `Alice` then `ValueError` (file is closed)**

`.readline()` (singular) reads just the next line of the file. The `with` block automatically closes the file when the block ends. `first_line` works fine (it was read *inside* the block). But `f.read()` on line 4 is *outside* the block. The file is already closed, so Python raises a `ValueError: I/O operation on closed file`.
````

#### Trace 10

```python
data = open("../data/scores.csv", "r").read().strip().split("\n")
print(len(data))
print(data[1])
```

- A) `3` then `Bob,82`
- B) `1` then `Alice,95\nBob,82\nCharlie,91`
- C) `3` then `Bob`
- D) Error: too many operations chained

````{admonition} Answer:
:class: toggle

**A) `3` then `Bob,82`**

This chains four operations: `open()` returns a file object → `.read()` returns the whole file as one string → `.strip()` removes trailing whitespace/newlines → `.split("\n")` splits into a list of lines. The result is `['Alice,95', 'Bob,82', 'Charlie,91']`: 3 items, and index `[1]` is `'Bob,82'`.
````

### Practice: file paths

If you want to test your answers, the folders for these exercises (`school/`, `webapp/`, `research/`, and `music_app/`) are in the `sample_files/` folder that I share with you. Each one has the program files in it (like `analysis.py`), so you can open a file from that program and see if your path works.

Each set starts with easier problems (same folder, subfolders) and builds up to harder ones (going up with `..`).

#### Practice Set 1: School project

```
school/
├── projects/
│   ├── project1/
│   │   ├── code/
│   │   │   ├── analysis.py      ← your program (for P1-P4)
│   │   │   └── notes.txt
│   │   └── data/
│   │       └── survey.csv
│   └── project2/
│       ├── main.py              ← your program (for P5)
│       └── output/
│           └── results.csv
├── notes/
│   └── lecture1.txt
└── grades.csv
```

**P1.** Your program is `analysis.py`. Open `notes.txt`, which is in the **same folder**.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "notes.txt"
```

The file is right next to your program, so you just use the filename. No path needed.
`````

**P2.** Your program is `main.py`. Open `results.csv`, which is in a **subfolder** called `output/`.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "output/results.csv"
```

Go into the `output/` subfolder, then the file. No `..` needed, since you're going *down*.
`````

**P3.** Your program is `analysis.py`. Open `survey.csv`, which is in a **sibling folder** (`data/`).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../data/survey.csv"
```

From `code/`, go up to `project1/` (`..`), then into `data/`, then the file.
`````

**P4.** Your program is `analysis.py`. Open `grades.csv`, which is **several levels up**.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../../../grades.csv"
```

From `code/`, go up to `project1/` (`..`), up to `projects/` (`../..`), up to `school/` (`../../..`), and there's `grades.csv`.
`````

**P5.** Your program is `main.py`. Open `lecture1.txt` (in the `notes/` folder).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../../notes/lecture1.txt"
```

From `project2/`, go up to `projects/` (`..`), up to `school/` (`../..`), then into `notes/`, then the file.
`````

**P6.** Your program is running from the `school/` folder. Open `survey.csv`, `lecture1.txt`, and `grades.csv`.

```{code-cell} ipython3
# fpath_survey = ???
# fpath_lecture = ???
# fpath_grades = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath_survey = "projects/project1/data/survey.csv"
fpath_lecture = "notes/lecture1.txt"
fpath_grades = "grades.csv"
```

From `school/`, everything is below you, so no `..` needed. `grades.csv` is right here, so it's just the filename.
`````

#### Practice Set 2: Web project

```
webapp/
├── src/
│   ├── pages/
│   │   ├── home.py          ← your program
│   │   └── styles.css
│   └── utils/
│       └── helpers.py
├── config/
│   └── settings.json
├── public/
│   ├── index.html
│   └── images/
│       └── logo.png
└── README.md
```

**P7.** Your program is `home.py`. Open `styles.css`, which is in the **same folder**.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "styles.css"
```

Same folder, so it's just the filename.
`````

**P8.** Your program is `home.py`. Open `helpers.py` (in the sibling `utils/` folder).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../utils/helpers.py"
```

From `pages/`, go up to `src/` (`..`), then into `utils/`, then the file.
`````

**P9.** Your program is `home.py`. Open `settings.json` (in the `config/` folder).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../../config/settings.json"
```

From `pages/`, go up to `src/` (`..`), up to `webapp/` (`../..`), then into `config/`, then the file.
`````

**P10.** Your program is `home.py`. Open `README.md` (at the top of the project).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../../README.md"
```

From `pages/`, go up to `src/` (`..`), up to `webapp/` (`../..`), and `README.md` is right there.
`````

#### Practice Set 3: Research project

```
research/
├── experiment1/
│   ├── raw_data/
│   │   └── responses.csv
│   └── scripts/
│       ├── analyze.py       ← your program
│       └── log.txt
├── experiment2/
│   └── raw_data/
│       └── responses.csv
├── shared/
│   └── templates/
│       └── report_template.txt
└── participants.csv
```

**P11.** Your program is `analyze.py`. Open `log.txt`, which is in the **same folder**.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "log.txt"
```

Same folder, so it's just the filename.
`````

**P12.** Your program is `analyze.py`. Open experiment 1's `responses.csv` (in the sibling `raw_data/` folder).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../raw_data/responses.csv"
```

From `scripts/`, go up to `experiment1/` (`..`), then into `raw_data/`, then the file.
`````

**P13.** Your program is `analyze.py`. Open experiment **2**'s `responses.csv`.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../../experiment2/raw_data/responses.csv"
```

From `scripts/`, go up to `experiment1/` (`..`), up to `research/` (`../..`), then into `experiment2/`, then `raw_data/`, then the file.
`````

**P14.** Your program is `analyze.py`. Open `participants.csv` (at the top level).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../../participants.csv"
```

From `scripts/`, go up to `experiment1/` (`..`), up to `research/` (`../..`), and `participants.csv` is right there.
`````

#### Practice Set 4: Music app

```
music_app/
├── library/
│   ├── rock/
│   │   └── tracks.csv
│   └── jazz/
│       └── tracks.csv
├── playlists/
│   └── my_playlists.csv
├── tools/
│   ├── organizer.py         ← your program (for P15-P18)
│   ├── settings.txt
│   └── output/
│       └── report.csv
└── config.json
```

**P15.** Your program is `organizer.py`. Open `settings.txt`, which is in the **same folder**.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "settings.txt"
```

Same folder, so it's just the filename.
`````

**P16.** Your program is `organizer.py`. Open `report.csv`, which is in a **subfolder** called `output/`.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "output/report.csv"
```

Go into the `output/` subfolder, then the file. No `..` needed.
`````

**P17.** Your program is `organizer.py`. Open `config.json` (one level up).

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../config.json"
```

From `tools/`, go up to `music_app/` (`..`), and `config.json` is right there.
`````

**P18.** Your program is `organizer.py`. Open the rock `tracks.csv`.

```{code-cell} ipython3
# fpath = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath = "../library/rock/tracks.csv"
```

From `tools/`, go up to `music_app/` (`..`), then into `library/`, then `rock/`, then the file.
`````

**P19.** Your program is running from the `music_app/` folder. Open the jazz `tracks.csv`, `my_playlists.csv`, and `config.json`.

```{code-cell} ipython3
# fpath_jazz = ???
# fpath_playlists = ???
# fpath_config = ???
```

`````{admonition} Answer:
:class: toggle

```python
fpath_jazz = "library/jazz/tracks.csv"
fpath_playlists = "playlists/my_playlists.csv"
fpath_config = "config.json"
```

From `music_app/`, everything is below you, so no `..` needed.
`````

### Practice: reading, writing, and iterating

Sample files for these exercises are in the `file_ops/` folder inside `sample_files/`. Write your code in `file_ops.py`, which is already there for you, right inside `sample_files/` and *next to* the `file_ops/` folder. So all the paths in the answers start with `file_ops/...`:

```
sample_files/
├── file_ops.py              ← your program
└── file_ops/
    ├── grocery_list.txt     (one item per line: milk, eggs, bread, ...)
    ├── scores.csv           (name,score: header row + 6 students)
    ├── todo.txt             (one task per line, 6 tasks)
    ├── contacts.txt         (name,email,phone per line, 5 contacts)
    ├── log.txt              (INFO/WARNING/ERROR log entries, 10 lines)
    ├── messy_names.txt      (names with messy whitespace and casing)
    └── inventory.txt        (item:quantity:price per line, 7 items)
```

#### Reading basics

**P20.** Read the entire contents of `file_ops/grocery_list.txt` into a single string and print it.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/grocery_list.txt", "r")
content = fhand.read()
print(content)
```
`````

**P21.** Read `file_ops/grocery_list.txt` using `.readlines()` and print how many items are on the list.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/grocery_list.txt", "r")
lines = fhand.readlines()
print(len(lines))
```
`````

**P22.** Read `file_ops/todo.txt` and print only the first task (the first line). Use `.readline()` (singular: it reads one line at a time).

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/todo.txt", "r")
first = fhand.readline()
print(first.strip())
```
`````

**P23.** Read `file_ops/scores.csv` into a string, then split it into lines and print the **second** line (the first data row, skipping the header).

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/scores.csv", "r")
content = fhand.read()
lines = content.strip().split("\n")
print(lines[1])  # "Joel,81"
```
`````

#### Writing basics

**P24.** Write your name and your favorite programming concept (on separate lines) to a new file called `file_ops/about_me.txt`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
with open("file_ops/about_me.txt", "w") as fhand:
    fhand.write("Joel\n")
    fhand.write("Dictionaries\n")
```
`````

**P25.** The file `file_ops/about_me.txt` now exists from P24. **Append** a third line that says `"INST126"` without erasing what's already there.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/about_me.txt", "a")
fhand.write("INST126\n")
fhand.close()
```

Key: use `'a'` (append), not `'w'` (write). `'w'` would erase the existing content!
`````

**P26.** Write a list of names to a new file called `file_ops/roster.txt`, one name per line.

```{code-cell} ipython3
names = ["Joel", "Sarah", "Rony", "Kacie"]
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
names = ["Joel", "Sarah", "Rony", "Kacie"]
with open("file_ops/roster.txt", "w") as fhand:
    for name in names:
        fhand.write(name + "\n")
```
`````

**P27.** Write a dictionary to a file called `file_ops/config.txt`, one `key=value` pair per line.

```{code-cell} ipython3
settings = {"debug": "True", "port": "8080", "host": "localhost"}
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
settings = {"debug": "True", "port": "8080", "host": "localhost"}
with open("file_ops/config.txt", "w") as fhand:
    for key, value in settings.items():
        fhand.write(f"{key}={value}\n")
```
`````

#### Iterating + filtering

**P28.** Iterate through `file_ops/log.txt` line by line. Collect only the lines that start with `"ERROR"` into a list, and print them.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
errors = []
fhand = open("file_ops/log.txt", "r")
for line in fhand:
    if line.startswith("ERROR"):
        errors.append(line.strip())
print(errors)
```
`````

**P29.** Iterate through `file_ops/grocery_list.txt`. Print only the items that are longer than 5 characters.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/grocery_list.txt", "r")
for line in fhand:
    item = line.strip()
    if len(item) > 5:
        print(item)
```
`````

**P30.** Iterate through `file_ops/contacts.txt`. Each line is `"name,email,phone"`. Print only the contacts with a `@umd.edu` email address, formatted as: `"{name}: {email}"`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/contacts.txt", "r")
for line in fhand:
    name, email, phone = line.strip().split(",")
    if email.endswith("@umd.edu"):
        print(f"{name}: {email}")
```
`````

#### Parsing + computing

**P31.** Read `file_ops/scores.csv` (has a header row). Parse each data line and compute the average score. Print `"Average: {avg:.1f}"`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/scores.csv", "r")
lines = fhand.readlines()
total = 0
count = 0
for line in lines[1:]:  # skip header
    name, score = line.strip().split(",")
    total += int(score)
    count += 1
print(f"Average: {total / count:.1f}")
```
`````

**P32.** Read `file_ops/inventory.txt`. Each line is `"item:quantity:price"`. Find and print all items that are out of stock (quantity is 0), formatted as: `"{item} — OUT OF STOCK"`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/inventory.txt", "r")
for line in fhand:
    item, qty, price = line.strip().split(":")
    if int(qty) == 0:
        print(f"{item} — OUT OF STOCK")
```
`````

**P33.** Read `file_ops/inventory.txt` and compute the total value of the inventory (quantity × price for each item). Print `"Total inventory value: ${total:.2f}"`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
fhand = open("file_ops/inventory.txt", "r")
total = 0
for line in fhand:
    item, qty, price = line.strip().split(":")
    total += int(qty) * float(price)
print(f"Total inventory value: ${total:.2f}")
```
`````

#### Cleaning + writing

**P34.** Read `file_ops/messy_names.txt`, clean each name (strip whitespace, convert to title case), and write the cleaned names to `file_ops/clean_names.txt`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
with open("file_ops/messy_names.txt", "r") as infile:
    with open("file_ops/clean_names.txt", "w") as outfile:
        for line in infile:
            clean = line.strip().title()
            outfile.write(clean + "\n")
```
`````

**P35.** Read `file_ops/log.txt`, count how many lines are INFO, WARNING, and ERROR, and write a summary to `file_ops/log_summary.txt` in the format:
```
INFO: 6
WARNING: 2
ERROR: 2
```

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
counts = {}
with open("file_ops/log.txt", "r") as fhand:
    for line in fhand:
        level = line.strip().split(":")[0]
        counts[level] = counts.get(level, 0) + 1

with open("file_ops/log_summary.txt", "w") as fhand:
    for level, count in counts.items():
        fhand.write(f"{level}: {count}\n")
```
`````

#### Read → process → write (full pipeline)

**P36.** Read `file_ops/scores.csv`, find all students who scored 90 or above, and write their names to `file_ops/honor_roll.txt` (one per line).

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
with open("file_ops/scores.csv", "r") as infile:
    lines = infile.readlines()

with open("file_ops/honor_roll.txt", "w") as outfile:
    for line in lines[1:]:  # skip header
        name, score = line.strip().split(",")
        if int(score) >= 90:
            outfile.write(name + "\n")
```
`````

**P37.** Read `file_ops/contacts.txt`, extract just the email addresses, and write them to `file_ops/emails_only.txt` (one per line).

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
with open("file_ops/contacts.txt", "r") as infile:
    with open("file_ops/emails_only.txt", "w") as outfile:
        for line in infile:
            name, email, phone = line.strip().split(",")
            outfile.write(email + "\n")
```
`````

**P38.** Read `file_ops/inventory.txt`, increase the price of every item by 10%, and write the updated inventory to `file_ops/inventory_updated.txt` in the same `"item:quantity:price"` format.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
with open("file_ops/inventory.txt", "r") as infile:
    with open("file_ops/inventory_updated.txt", "w") as outfile:
        for line in infile:
            item, qty, price = line.strip().split(":")
            new_price = float(price) * 1.10
            outfile.write(f"{item}:{qty}:{new_price:.2f}\n")
```
`````

**P39.** Read `file_ops/todo.txt` and `file_ops/grocery_list.txt`. Combine them into a single file called `file_ops/combined_tasks.txt`. Add a section header before each group: `"=== TODO ==="` and `"=== GROCERIES ==="`.

```{code-cell} ipython3
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
with open("file_ops/combined_tasks.txt", "w") as outfile:
    outfile.write("=== TODO ===\n")
    with open("file_ops/todo.txt", "r") as f:
        for line in f:
            outfile.write(line)

    outfile.write("\n=== GROCERIES ===\n")
    with open("file_ops/grocery_list.txt", "r") as f:
        for line in f:
            outfile.write(line)
```
`````

## Common errors with files

### Can't find the file: FileNotFoundError

```{code-cell} ipython3
:tags: [raises-exception]

fhand = open("mbox-email-receipts.txt", 'r')
print(fhand.read())
```

In basically all cases, the issue/mismatch is between your understanding of where the thing is (path) or what its name is (fname) and what you actually told Python.

This could be a:
- Misspelling (remember how literal Python is?)
- Wrong/missing directions (e.g., missing a folder, or a `..`)
- Python running from a different folder than you think (see "where am I?" above). `os.getcwd()` tells you where Python actually is.

### Wrong connection type/permission: UnsupportedOperation

```{code-cell} ipython3
# opened in read mode, and reading works fine
fhand = open("assets/mbox-email-receipts.txt", 'r')
print(fhand.read())
fhand.close()
```

```{code-cell} ipython3
:tags: [raises-exception]

# opened in read mode
# but tried to write to it
fhand = open("assets/mbox-email-receipts.txt", 'r')
print(fhand.write("Hello world"))
```

## Writing different kinds of things to files

Often we just pass strings directly into `.write()` to write data to a file. But sometimes we want to write specific kinds of data structures to a file and preserve its structure in some way. One example is saving a dictionary to a file.

We could write the dictionary to the file like this:

```{code-cell} ipython3
d = {"a": 1, "b": 2, "c": 3}
with open("dictionary.txt", "w") as f:
    f.write(str(d)) # write the string representation of the dictionary to the file
```

But sometimes you want to write the dictionary in a more structured way, like [JSON](https://www.json.org/json-en.html), which stands for JavaScript Object Notation. JSON is a standard way to write data structures as strings, so that programs can pass data to each other (often over the Internet) and read it back in with the same structure.

To do this, we can use the `json` library to neatly package up a dictionary to be able to write it to a file and have confidence that it retains its essential structure and can easily be read back into a dictionary from a file.

The code for doing so might look like this:

```{code-cell} ipython3
import json
# write the dictionary to a file in JSON format
with open("dictionary.json", "w") as f:
    str_d = json.dumps(d, indent=4) # convert the dictionary to a JSON string, with an indentation of 4 spaces
    f.write(str_d) # write the JSON string to the file
```

Then the contents of the file will look like this:

```
{
    "a": 1,
    "b": 2,
    "c": 3
}
```

This is nice and easy to read for humans, and especially pays off for longer and more complex dictionaries. For instance:

```{code-cell} ipython3
complex_d = {
    "a": 1,
    "b": 2,
    "c": {
        "d": 3,
        "e": 4
    },
    "f": [5, 6, 7],
    "g": {
        "h": 8,
        "i": {
            "j": 9,
            "k": 10
        }
    }
}

with open("complex_dictionary.json", "w") as f:
    str_d = json.dumps(complex_d, indent=4) # convert the dictionary to a JSON string, with an indentation of 4 spaces
    f.write(str_d) # write the JSON string to the file
```

The `.json` file contents will look like this:

```
{
    "a": 1,
    "b": 2,
    "c": {
        "d": 3,
        "e": 4
    },
    "f": [
        5,
        6,
        7
    ],
    "g": {
        "h": 8,
        "i": {
            "j": 9,
            "k": 10
        }
    }
}
```

Instead of
```
{'a': 1, 'b': 2, 'c': {'d': 3, 'e': 4}, 'f': [5, 6, 7], 'g': {'h': 8, 'i': {'j': 9, 'k': 10}}}
```

As a bonus, you can use the `json.loads()` function to read the contents of a `.json` file directly into a dictionary in a Python program, like this:

```{code-cell} ipython3
with open("dictionary.json", "r") as f:
    str_d = f.read() # read the contents of the file into a string
    d = json.loads(str_d) # convert the JSON string back to a dictionary
    print(d)
```

The `dump()` and `load()` functions from the `json` library make this work even simpler!

```{code-cell} ipython3
# write the dictionary to a file in JSON format
with open("dictionary.json", "w") as f:
    json.dump(d, f, indent=4) # convert the dictionary to a JSON string, with an indentation of 4 spaces, and write to f
```

```{code-cell} ipython3
with open("dictionary.json", "r") as f:
    d = json.load(f) # read the contents of the JSON file into a dictionary
    print(d)
```

### Aside: What is a library?

You can think of a library (also called a module) as a **collection of functions and data structures**. You *import* a library (or subsets of it) into your program so you have access to special functions or data structures.

You've actually been using two kinds of "already there" code all semester. The first is Python's **built-ins**: functions like `print()` and `len()`, and data structures like `str` and `dict`. These are available every time you fire up Python, no `import` needed ([here's the full list of built-in functions](https://docs.python.org/3/library/functions.html)).

The second is the rest of Python's **standard library**: a big collection of libraries that come installed with Python, but that you *do* have to `import` before you can use them. `os` and `json` are both part of the standard library, which is why we write `import os` and `import json` first. ([Here's the full list of what's in the standard library](https://docs.python.org/3/library/index.html), if you're curious.)

Beyond the standard library, there are thousands of libraries that other people have written, which you have to install first (e.g., `pandas`).

As you advance in your programming career, you will often find that you want to solve some (sub)problems that others have tried to do, and wrote a collection of functions and/or data structures to solve those problems really well, and saved that collection into a library that others can use. Take advantage of this!

For instance, `os` is a library that has convenient functions for handling files:

```{code-cell} ipython3
# import the os library
import os
# see the current working directory
print(os.getcwd())
# list the contents of the current working directory
print(os.listdir())
# check if a file exists
print(os.path.exists("assets/mbox-email-receipts.txt"))
# make a file path using os.path.join
path = os.path.join("assets", "mbox-email-receipts.txt")
print(path)
```

The `import` keyword followed by the name of the library makes the functions and data structures in the library available to your running Python interpreter. This is analogous to how `def` makes a function available for your program to call/use.

Once you import a library, you can access the functions in that library by first declaring the name of the library (e.g., `json`), then a `.`, then the name of the function (e.g., `dumps()`): notice that the syntax is similar to calling methods for data structures (e.g., `some_list.append()`).

## Practice: reading and writing JSON

These use two more sample files in `file_ops/` (write your code in `file_ops.py` again):
- `file_ops/courses.json`: a dictionary of course codes to course info
- `file_ops/playlist.json`: a playlist with nested track data

**P40.** Read `file_ops/courses.json` into a Python dictionary using the `json` library. Print the instructor for INST126.

```{code-cell} ipython3
import json
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
import json
with open("file_ops/courses.json", "r") as f:
    courses = json.load(f)
print(courses["INST126"]["instructor"])
```
`````

**P41.** Read `file_ops/courses.json`, add a new course `"INST314"` with title `"Statistics"`, instructor `"Kacie"`, and credits `3`. Write the updated dictionary to a new file called `file_ops/courses_updated.json`.

```{code-cell} ipython3
import json
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
import json
with open("file_ops/courses.json", "r") as f:
    courses = json.load(f)

courses["INST314"] = {"title": "Statistics", "instructor": "Kacie", "credits": 3}

with open("file_ops/courses_updated.json", "w") as f:
    json.dump(courses, f, indent=4)
```

Note the read-modify-write pattern: load the JSON, change the dictionary in Python, then dump it out. (We write to a new file here so the original stays the same for the other problems. In your own programs, writing back to the same file is common too.) Using `indent=4` keeps the file human-readable.
`````

**P42.** Read `file_ops/playlist.json`. Print the playlist name, then print each track formatted as: `"{title} by {artist} ({duration_sec}s)"`.

```{code-cell} ipython3
import json
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
import json
with open("file_ops/playlist.json", "r") as f:
    playlist = json.load(f)

print(playlist["name"])
for track in playlist["tracks"]:
    print(f"{track['title']} by {track['artist']} ({track['duration_sec']}s)")
```
`````

**P43.** Read `file_ops/playlist.json`, add a new track (`{"title": "Sunset Drive", "artist": "Waves", "duration_sec": 275}`), and write the updated playlist to a new file called `file_ops/playlist_updated.json`.

```{code-cell} ipython3
import json
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
import json
with open("file_ops/playlist.json", "r") as f:
    playlist = json.load(f)

playlist["tracks"].append({"title": "Sunset Drive", "artist": "Waves", "duration_sec": 275})

with open("file_ops/playlist_updated.json", "w") as f:
    json.dump(playlist, f, indent=4)
```

Since `playlist["tracks"]` is a list, we can `.append()` a new track dictionary to it. Then we write the whole thing out. This is the same read-modify-write pattern, and it works with nested data too.
`````

**P44.** Create a dictionary of your 3 favorite movies, each mapping to a dictionary with `"year"` and `"genre"`. Write it to `file_ops/my_movies.json`, then read it back and print it to verify.

```{code-cell} ipython3
import json
# your code here
```

`````{admonition} Answer:
:class: toggle

```python
import json
movies = {
    "The Matrix": {"year": 1999, "genre": "sci-fi"},
    "Spirited Away": {"year": 2001, "genre": "animation"},
    "The Dark Knight": {"year": 2008, "genre": "action"}
}

with open("file_ops/my_movies.json", "w") as f:
    json.dump(movies, f, indent=4)

# verify
with open("file_ops/my_movies.json", "r") as f:
    loaded = json.load(f)
print(loaded)
```
`````
