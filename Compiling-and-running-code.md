# Compiling and running code

Let's start with the following code in a file called `hello.swift`

```swift
print("Hello, world!")
```

## Compiling code

```bash
$ swiftc hello.swift
```

This command runs the **swift compiler**, translating the *human-readable* text file `hello.swift` into the *machine-readable* binary executable file `hello` (or, if you're on Windows, possibly `hello.exe`).

```bash
$ ls
tour tour.swift
```

## Running your code

```bash
$ ./tour
Hello, world!
```
