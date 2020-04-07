# Implement unit testing

**Developers use unit tests to test whether the code works accordingly and outputs the right outcome. The reason it's called unit testing is because it's applicable for code that is split into modules.**
<hr>

## Table of contents
* **[Unit testing frameworks](#unit-testing-frameworks)**
* **[Implementation](#implementation)**
* **[Resources](#resources)**
<hr>

## Unit testing frameworks
### Mocha
Mocha is a javascript testing framework that works with Nodejs. With Mocha it's also possible to run your test asynchronous. This really comes in handy when trying to implement integration tests. No clue what i'm talking about? Yeah, me too. The way I interpreted it is as follows:

There are three fundamentals when you're trying to include unit tests in your code. 
* Assertion
* Unit tests
* Integration tests

#### Assertion
With Assertion you can see if something is true, truthy, false or falsy. Sounds really logical right, when trying to test your code.

#### Unit tests
As we've established unit testing is where you tests your modules individually to check whether everything works as it's supposed too. In your unit tests you will make use of **assertions**.

#### Integration tests
Integration test is where thing get a little more tricky. Here you will run your test through different modules asynchronous. Might be harder to check tho where your test will fail. Sometimes you will run Integration tests unknowingly, this might indicate that you need to refactor your code because it's not rightly structured. 
<hr>

One thing to note about Mocha tho, is that is has no _assertion_ framework build into it. This allows you to use an assertion library, based on personal preference. Nodejs has an _assertion_ library which you can include in your test files. When researching I found that a lot of user either used the Node version or Chai as an _assertion_ framework. This is probably the library I will be using too, when implementing unit tests. 

Why choose Mocha, that has no assertion framework, over another unit testing framework then? Great question. One I really do not have an answer to at this moment in time, other than it's much easier to use then other frameworks and it allows you the freedom to pick your own assertion library. Seeing as I do not have any experience with unit testing yet, it's hard to say what assertion library works the best for me, but many are raving about *Chai*. So that's it then? 

Easy to leave it there of course, but I did look into *Jasmine*. Another unit testing framework that has **EVERYTHING** build into it, sounds like the dream right? For some it might, others not so much. Jasmine can be tricky when trying to implement asynchronous testing, because you have to call the done() function every time. When your promise fails your done won't be executed and you will get a generic message ```Timeout exceeded```, which is not saying much. You can work around this when using _finally_ in your ```try``` statement. With Mocha your promise will just break and your test will fail. 
<hr>

## Implementation
The best way to use mocha is to create a ```test``` directory where all your test files will be structured, according to your code file structure. This makes your test directory easier to read. With Mocha you don't have to export or require it. This is because Mocha _dumps_ everything into the global namespace, making it accessible everywhere. Why? Their argument is that it's reduces the boilerplate.

In your test file you can create a **Suite**. To create a suite you can use the following function ```describe(title,callback)```. In this function you will write your test, by requiring **middelware** you want to test. 
<hr>

## Resources 
* [Testing Node.js with Mocha - FreeCodeCamp](https://www.youtube.com/watch?v=Bs68k6xfR3E)
* [Intro to Mocha](https://github.com/boneskull/intro-to-mocha)
* [Intro To JavaScript Unit Testing With Mocha JS & Chai - Traversy media](https://www.youtube.com/watch?v=MLTRHc5dk6s)
