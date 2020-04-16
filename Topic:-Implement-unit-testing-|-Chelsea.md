# Implement unit testing

**Developers use unit tests to test whether the code works accordingly and outputs the right outcome. The reason it's called unit testing is because it's applicable for code that is split into modules.**
<hr>

## Table of contents
* **[Unit testing frameworks](#unit-testing-frameworks)**
* **[Implementation](#implementation)**
* **[Conclusion](#conclusion)**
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

In your test file you can create a **Suite**. To create a suite you can use the following function ```describe(title,callback)```. In this function you will write your test, by requiring for example **middleware** or routes you want to test. 

You can create something like so: 
```
const sayHi = () => {
    return 'hello'
}

export.modules = sayHi
```
And then your test will look something like this. 
```
const { assert } = require('chai')
// require sayHi function

// Test suite
describe('sayHi', () => {
    it('sayHi returns hello', () => {
        assert.equal(sayHi(), 'hello')
    })
})

```

This test will obviously pass! ```it``` describes what should be the desired outcome of the test. 
```
sayHi
    ✓ sayHi returns hello
``` 
This message will be logged in the terminal after running the test.

Now we might be running a bit ahead of ourselves, so let's begin with installing mocha and chai into our project. These are devDependencies ```npm install mocha chai --save-dev``` Boom done. Now we want to include a test script into our **package.json.** The test script will look something like so ```"test": "mocha ./server/js --recursive"``` depending on where the files are you want to test. ```--recursive``` will find the test files in your subdirectories, because you want your test folder to be structured as your codebase. 

Time to create a test folder! 

![test folder](https://i.pinimg.com/originals/79/90/b1/7990b12fa90179a1b14d8f4dd87d4f61.png)

For my test I would like to see if my routes return with **status(200)**. This works like so. 
```
const chai = require('chai')
const { should } = require('chai')
const chaiHttp = require('chai-http')
const server = require('../../index')

chai.use(chaiHttp)

describe('detail', () => {

    let id = '5e6eb1e91fb56ed742214fe3'
    it('id should return a string', () => {
        assert.isString(id)
    })

    it('detail route should return 200', (done) => {
        chai.request(server)
        .get(`/${id}`)
        .end((err, res) => {
            should()
            res.should.have.status(200)
            done();
         });
    })
})
```
This time the test failed 🙁
```
 1 failing

  1) detail
       index route should return 200:

      Uncaught AssertionError: expected { Object (_events, _eventsCount, ...) } to have status code 200 but got 500
      + expected - actual

      -500
      +200
```

But this is actually something we want to see so we can improve our code! It threw an error because the database collection could not be found. 
<hr>

## Conclusion
My unit tests can be found [here](https://github.com/chelseadoeleman/dating-app-feature). The reason it isn't included in the code is because I had some issues with **babel**. I was unable to run my test script to see how unit testing works. This was because the code needed to be compiled with **babel**. It was like a never ending cycle of errors that were thrown at me, so to still show something I decided to implement unit testing into my own feature. With the little time I had left it's nowhere near as good as I wanted it to be, but I did learn a lot from unit testing, hence the reason why I chose to do it in the first place! 

I did struggle a bit with differentiating unit test and integration test, because sometimes and especially when trying to write a check for my routes it something felt more like integration testing, instead of unit testing. Also I found that a lot of the resources were kinda old mostly 2018 and some even before that.  

We often forget how important it is to test your code, so even though it's a bit of a hassle I do want to try to use it a lot more! Also practice makes perfect, so hopefully it will turn out much better 😊.
<hr>

## Resources 
* [Testing Node.js with Mocha - FreeCodeCamp](https://www.youtube.com/watch?v=Bs68k6xfR3E)
* [Intro to Mocha](https://github.com/boneskull/intro-to-mocha)
* [Intro To JavaScript Unit Testing With Mocha JS & Chai - Traversy media](https://www.youtube.com/watch?v=MLTRHc5dk6s)
* [Mocha VS Jasmine](https://medium.com/@praveenjanakarajan/jasmine-or-mocha-66942388b196)
* [Routes](https://medium.com/@asciidev/testing-a-node-express-application-with-mocha-chai-9592d41c0083)
* [Chai guidance](https://www.chaijs.com/guide/styles/)

**Errors**
* [RegeneratorRuntime](https://babeljs.io/docs/en/babel-polyfill/)
* [Babel and Mocha](https://dev.to/bnorbertjs/my-nodejs-setup-mocha--chai-babel7-es6-43ei)
* [Running test script with mocha](https://mochajs.org/#usage)
* [Should chai error](https://stackoverflow.com/questions/43975055/how-to-resolve-cannot-read-property-should-of-undefined-in-chai)


