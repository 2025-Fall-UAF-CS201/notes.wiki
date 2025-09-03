# git

A **git repository** is a directory. 

```bash
$ pwd
```

## git add

Inside this folder is a *hidden* subdirectory called `.git`, which is where the version control files are actually stored.

After editing a file, `git add` tells `git` that the provided file(s) have changed, and should be included in the next commit.
```bash
$ git add tour.swift
```

#### Metaphor: packing a box

Every time you run `git add`, think about adding an item into a box. Each change to a file is on a piece of paper. Those changes get put into the box using `git add`.


## git commit

After adding one or more files using `git add`, the next step is to run `git commit`. When you run `git commit` you will provide a human-readable description of what changed since the last commit.

```bash
$ git commit -m "This is a single-line summary of my recent changes.

This is a longer description. 
It might be 2 or 3 sentences long."
```

#### Metaphor: closing and labeling the box

If `git add` adds contents to a box, think about `git commit` as taping the box shut and labeling its contents.


## git push

After running `git commit`, the next step is to send your labeled changes to the remote git repository on `github.com`. Doing so lets the instructor see, grade, and provide feedback on your work.

```bash
$ git push
```

#### Metaphor: shipping the box

If `git add` adds contents to a box, and `git commit` closes and labels its contents, think about `git push` as shipping the box to its final destination.


## git log

Inside every git repository folder is a *hidden* subdirectory called `.git`, which is where the version control files, including the log messages, are actually stored.

Running `git log` prints the descriptions that go with each previous `git commit` 

```bash
$ git log
```

## git status

Use `git status` to determine if you need to run `git add`, `git commit`, or `git push`

Let's say you just created a new file, called `foo.swift`. Here's what you should see if you run `git status`

```bash
$ git status

On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	foo.swift

nothing added to commit but untracked files present (use "git add" to track)
```

The message tells us what to do: run `git add` on `foo.swift`

```bash
$ git add foo.swift
```

After running `git add`, we can now run `git status` again.

```bash
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   foo.swift
```

This time, `git status` tells us that the change is ready to be committed.

```bash
$ git commit -m "Created new file foo.swift"
```

After the commit, we can run `git status`

```bash
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

We see from this message that there is "nothing to commit", and that it's time to run `git push` to send the changes to the remote repository.

```bash
$ git push
```

Eventually, you will edit your file(s). After making changes to a file, `git status` will show you that you once again need to run `git add` on `foo.swift`

```bash
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   foo.swift

no changes added to commit (use "git add" and/or "git commit -a")
```
