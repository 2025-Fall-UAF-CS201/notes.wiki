* print

```swift
print("Hi there")
```

* for loop

```swift
let greetings = ["Hello there", "Hi", "Great job getting out of bed"]
let sequence = ["CS 201 students", "y'all", "and Dr. Chappell"]

for greeting in greetings {
   for person in sequence {
      if greeting == "Hi" {
          print("I don't want to say \(greeting)")
      } else {
        print(greeting, person)
      }
   }
}
```

* CommandLine.arguments
* conditional (if statement)
* == check for equality
* != check for inequality
* some mechanism for iterating through 1, 2, 3
* nested loops