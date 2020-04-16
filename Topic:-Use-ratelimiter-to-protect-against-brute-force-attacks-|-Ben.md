# Research

## Brute force attacks

A brute force attack is the cyber equivalent of trying every key that is possible on your door lock.
Guessing passwords for a user can take a long time, so hackers developed tools to do the job faster.
A standard brute forcer attack would be a hacker choosing a target and running possible passwords against that username. It can also be done by reversing it, this would be called a reverse brute force attack. 
When hackers run a reverse brute force attack they simply start with a known password - for example leaked passwords that are leaked online -  and keep on searching usernames until it finds one that matches the password. 

Brute force attacks can be divided in three categories:

1. Traditional Brute Force Attack: `Trying all possible combinations to guess the password.`
2. Dictionary Attacks: `Using a custom wordlist, which contains a list of all possible username and password combinations`
3. Hybrid Attacks: `A combination of a traditional brute force attack and dictionary attacks`

Some of the tools that are used for brute force attacks are:

* John the Ripper

`John the Ripper (JTR) is an open source password cracker; it’s one of the fastest password crackers around and is pre-installed in Kali Linux OS. It can be used to perform both bruteforce attacks and dictionary-based attacks. It also comes with a pre-installed wordlists.`

* SAMInside

`SAMInside is a security tool compatible with only Windows operating systems and allows lost passwords and locked systems to be unlocked and accessed with a complex, but easy to use system of password recovery.`

* THC Hydra

`THC hydra is one of the oldest password cracking tools developed by “The Hackers Community“. By far, Hydra has the most protocol coverage than any other password cracking tool as per our knowledge, and it is available for almost all the modern operating systems. THC Hydra can perform rapid dictionary attacks against many protocols such as Telnet, FTP, HTTP, SMB etc.`

## Defending against brute force attacks

Brute force attacks need time to run. Attacks can take weeks, months or even years to provide anything usable. A way of defending against these brute force attacks is by simply increasing the time required for a hacker to get the desired results. 

This can be done by:

1. Increase password length
2. Increase password complexity
3. Implement captcha
4. Use Multi-factor authenthication
5. Limit login attempts

In my case I will be limiting the login attempts a user can do before they are locked out of retrying.
After searching online I found that there are many packages with different features that can limit the login attempts. These are the following packages I found that I think are the most useful with limiting the login attempts:

1. express-rate-limit
2. rate-limiter-flexible

Essentially these packages can do the same thing, but rate-limiter-flexible has more features and has a wider range of storage options. The first package I tried was rate-limiter-flexible because I saw that it supported storage with mongoose and it had an extensive wiki on how rate-limiter-flexible can be implemented on certain endpoints. These were the following things I encountered while trying to make a limiter function using this package:

* I couldn't get to use my rate limiter function in rate-limiter-flexible to connect to the mongoose store.
* The wiki of this package was indeed extensive but it provided examples that were way to complex for me and I could hardly understand it. 

After that I tried the the express-rate-limit package and it seemed much more simple to me and I could actually understand what they were explaining on the wiki page on how you can implement rate limiting on your application with this package. I discovered that with this package you automatically get the remote address of a user without having to specify this in the function itself. This was something I had to do in rate-limiter-flexible and I encountered many errors with it, mainly due to me not understanding it. Express-rate-limit also supports using process memory for storage and in case you want to use a remote storage this is possible as well. So if the rate limiting functions are required to get more complex in the future this package provides the features to make it possible. 

# Implementation of rate-limiting

For the implementation of rate-limiting I created two functions that would defend against brute force attacks on two different endpoints. These two being the registering of a account and logging in. 

```javascript

// Log in limit
const logInLimit = rateLimit({
  windowMs: 60 * 60 * 1000 * 24, // Time window of 24 hours
  max: 100, // Limit each ip to 100 requests per windowMS (1 hour)
  delayMs: 0, // Delaying is disabled - full speed until requests by ip have reached the limit
  handler: function(req, res) {
    res.render('error')
  },
})

```

For the login endpoint I created a function that gives a ip address a max limit of 100 requests in a time window of 24 hours. If the max limit is reached within the specified time window the handler renders the error page and locks the ip address out of logging in. 

```javascript

app.post(
  '/login-authenticate',
  logInLimit,
  auth.authenticate('local', {
    successRedirect: '/home',
    failureRedirect: '/login',
    failureFlash: loginFail,
    successFlash: loginSucces,
    session: true,
  }),
)

```

This function thereafter assigned to the login post request. 

```javascript

// Create account limit
const createAccountLimiter = rateLimit({
  windowMs: 60 * 60 * 1000 * 24, // Time window of 24 hours
  max: 3, // Limit each ip to 3 requests per windowMS (24 hours)
  delayMs: 0, // Delaying is disabled - full speed until requests by ip have reached the limit
  handler: function(req, res) {
    res.render('error')
  },
})

```

For the registering an account endpoint I create a rate limit function where an ip address is limited to creating three accounts within a time period of 24 hours. When this max limit is error page gets rendered. 

```javascript

// Rate limit on endpoints
app.use('/register-user', createAccountLimiter)

```

The function is thereafter assigned to the registering an account endpoint.

# Resources

* [Brute force attack](https://www.varonis.com/blog/brute-force-attack/)
* [Tools](https://www.yeahhub.com/top-10-popular-bruteforce-hacking-tools-2019/)
* [Brute force attack source 2](https://www.kaspersky.com/resource-center/definitions/brute-force-attack)
* [Express-rate-limit](https://www.npmjs.com/package/express-rate-limit)
* [Rate-limiter-flexible](https://www.npmjs.com/package/rate-limiter-flexible)













