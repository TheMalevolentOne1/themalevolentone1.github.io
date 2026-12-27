---
tags:
  - Video-Notes
  - Playlist
---
[[Video Notes]]

---
# Theory of Go Testing
[Unit Testing Go Project Examples](https://github.com/TheMalevolentOne1/Learning-Go-Projects/tree/main/Go%20Unit%20Testing%20Projects)
## [Introduction To Unit Testing](https://www.youtube.com/watch?v=zcNpGMt9E9U&list=PLUPX0GqOeHZislC83aKWgZ4T6HF26kKHh&index=1&pp=iAQBmAkA)
>[!note]
>Test early. Test often.

Unit Testing is to valid each part of a program by validating that it performs as expected in isolation, and independent of other 'units' or external dependencies.
### Popular Unit Testing Frameworks
- [GoMock](https://pkg.go.dev/github.com/golang/mock/gomock) (GoLang)
- [JUnit](https://junit.org/) (Java)
- [PyTest](https://docs.pytest.org/en/stable/) (Python)
- [Jasmine](https://jasmine.github.io/) (JavaScript)

```mermaid
mindmap
  root((🧪 Characteristics of a **Good** Unit Test))
    ⏱️ Timely
    🎯 Truly **Unit** *NOT* Integration Tests
      🔀 **CAN** run in parallel with Other Tests
      🚫 **DOES NOT** talk to a Database
      🌐❌ **DOES NOT** communicate across the Network
      ⚙️❌ **DOES NOT** require special changes to the environment
    ☑️ Self-Checking
    🔒 Isolated
    🔁 Reliable
    ⚡ Fast
    📐 Consistent
```

### Benefits of Unit Testing
- Isolation from other units and external dependencies.
- Improved Code Quality through Test Verification.
- Code Coverage measures the proportion of code executed during testing which helps identify additional test areas.
- Increased confidence in code accuracy.
- Regression detection for unintended behaviour.
- Refactoring and Maintenance through reliable means of testing the end result stays the same with changes.
- Collaboration and Teamwork through multiple team members being able to validate through similar tests the same function.
### What is **not** a Unit Test
It is not a Unit Test if any of the following conditions are *true*:
- It 'talks' to a database.
- It communicates across the network.
- It cannot run in parallel with other tests.
- Special changes have to be made to the environment itself.

>[!note] Clarifying 'Special Changes'
> 
> > [!important] The purpose of the test is reproducibility and consistency.
> 
> Changes or requirements that prevent another developer from running the test independently on their own machine without additional manual configuration.
> 
>## For example
>- **Acceptable:** to create a temporary file during it a test.
>- **Not acceptable:** Requiring a pre-existing temporary file for the test to execute. The test should create, simulate and clean up its own resources.
>

## [Mocks, Stubs and Fakes](https://www.youtube.com/watch?v=Ir7dl7XX9r4&list=PLUPX0GqOeHZislC83aKWgZ4T6HF26kKHh&index=2&pp=iAQBmAkA)
**Mocking** is a technique used to replace external dependencies (e.g. Database, third party libraries, networking, etc) with objects intended to simulate their behaviour, also known as *replacement objects* which include:
- Stubs - Simplified implementation of a dependency that returns pre-defined responses. 

```mermaid
flowchart LR
    T["Test"] -- "calls Greet()" --> C["Code under test"]
    C -- "asks for greeting" --> S["Stub"]
    S -- "canned: 'Hello'" --> C
    C -- "result" --> A["Assert result is 'Hello, Sam'"]
```

- Mocks - Configured simulations of a dependency to verify interactions whether as arguments, parameters, call counts, or call order (if multiple sent), etc and provides canned responses to a limited capability.

```mermaid
flowchart LR
    T["Test"] -- "OpenDoor(TestDoor)" --> C["Controller"]
    C -- "Open(TestDoor)" --> M["MockDoorService"]
    M --> V["Verify Open was called once with TestDoor"]
```

- Fakes - A working but simplified implementation of a dependency, which takes shortcuts that make it unsuitable for production (e.g. an in-memory database).

```mermaid
flowchart LR
    T["Test"] -- "register 'Sam' twice" --> C["Caller"]
    C -- "save / find" --> F["FakeUserAccounts"]
    F <--> M[("In-memory map")]
    C -- "result" --> A["Assert: second attempt is rejected"]
```

#### Focusing on a Single Unit Test i.e. The Database Stub
[Example Below in Go Code](https://github.com/TheMalevolentOne1/Learning-Go-Projects/tree/ffea45e8e5263d8e64433877a1a2e3565cb2ce59/Go%20Unit%20Testing%20Projects/2%29%20Database%20Handler%20Stub%20Example/)

```mermaid
flowchart LR
	A["Database Handler"]
	A -. "4. Write order (no call assertions)" .-> B[("Database Stub")]
	B -. "5. Return pre-defined response" .-> A
```

>[!note]
>Stubs provide **canned responses**, exceptions, or return values to isolate the system under test from indirect inputs.
## Mocks
Mocks provide more control and flexibility than stubs, as it *controls the output* and *verifies the interactions* with dependencies, allowing it to assert expectations about how the code uses the dependency.
### [Controller Example](https://github.com/TheMalevolentOne1/Learning-Go-Projects/tree/main/Go%20Unit%20Testing%20Projects/3%29%20Door%20Controller%20Example/src)

```mermaid
flowchart LR
	B[Controller]
	
	B -- open() call --> C
	B -- closed() call --> C
	
	C[Door Mock]
	
	B -- open() call --> D
	B -- closed() call --> D
	
	D[Window Mock]
	
```

>[!important] In this circumstance `Controller` is the *SUT* (*System Under Test*) and `Door` and `Window` are the **mocks** simulating the behaviour of their intended objects, to allow interactions to be verified.
## Fakes
Fakes provide a more accurate simulation of the dependency despite having limited capabilities. For example:
- A fake web service.
- A fake mail server.
- A fake file transfer.

[Fakes Accounts Login](https://github.com/TheMalevolentOne1/Learning-Go-Projects/tree/main/Go%20Unit%20Testing%20Projects/4%29%20Fake%20Account%20Password%20Example)

```mermaid
flowchart LR
	B["FakeAccount"]
	C[("Hashed Passwords Map<br/><sub>In-Memory Account Storage</sub>")]

	B -. key: email .-> C
	C -. value: hashed password .-> B
```

## [Testing Package in GoLang](https://www.youtube.com/watch?v=eWzV8zsVOI4&list=PLUPX0GqOeHZislC83aKWgZ4T6HF26kKHh&index=3&pp=iAQBmAkA)
The [`Testing`]() Package in Go is a framework for writing and executing tests. There are three types of testing types:
- `testing.T` - Report test failures and manage Test Execution.
  - Error, Errorf, Fatal, Fatalf, Log, Logf, Helper, Parallel, Skip, Cleanup, etc 
- `testing.B` - Writing and running Benchmark Tests.
- `testing.F` - [Fuzz](https://en.wikipedia.org/wiki/Fuzzing) Testing.

## [`testing.T`, Functions, Table-Driven Testing](https://www.youtube.com/watch?v=DEU_R__wv24&list=PLUPX0GqOeHZislC83aKWgZ4T6HF26kKHh&index=4&t=1779s&pp=iAQBmAkA)

## [Making a Mock in GoLang Example]()

## [Mocking an External Dependency using GoMock](https://www.youtube.com/watch?v=IwrTDgvkRaU&list=PLUPX0GqOeHZislC83aKWgZ4T6HF26kKHh&index=6&pp=iAQBmAkA)

