Saibaba Vinayakaya Namaha!
------- ------------------
Something from the [npm docs](https://docs.npmjs.com/getting-started/what-is-npm) 

> npm makes it easy for Javascript developers to share the code that they've created to solve particular problems, and for other developers to reuse that code in their own applications.

triggered me into thinking!

When there was no node and no npm, when JavaScript was running only in the browser and people marked JavaScript as a mere toy language, how was code reused? 

In the days of yore, people trying to make a page dynamic had to write JavaScript. And probably they would just find something on the internet and just use that. If the code was not correct, or had bugs, then there was no way to know if that had been fixed in the original source or who to approach to correct it. Either you had to find something entirely new that solved your particular problem or modify the code that had been copied over. May look unclean. But that was how it was!

And then i started thinking more...

A complex problem can probably be decomposed in to smaller problems. And hopefully these smaller problems are simple enough and generic enough that you could completely reuse the solution you have arrived at. It might be easy to code this solution up and also test it. An aggregation of such solutions maybe could then turn into a library of solutions. Imagine many such libraries of solutions, grouped by context. But of course, we do not need to. They can be just a little thing that solves one problem and does it well. As i had observed today, npm says.

> What can you make with 250,000 building blocks?

`Building blocks` are a great way to look at how to organize a solution. You decompose a problem and solve tiny pieces of it. Well, of course, if someone else has solved it, then that's neat. Just use that. 

The next time we look at a problem, it might immediately hit us "Oh yeah! We solved this.. there. Let's go reuse this". That's terrific. And then a brilliant idea hits you "Can i share all my beautiful code with the world?"

A package manager makes code reuse simple. Package managers such as npm, gem, nuget, maven all solve this problem of code reuse. They are a tool to access a repository of code libraries. 

As of today, when i go to npm i see

> The npm registry hosts over a quarter million packages of reusable code — the largest code registry in the world.

That's amazing! It's beautiful.

Coming back to our earlier thought of "Oh, there are bugs! Now what?"

Package Managers usually target a registry. And these registries are how we can find reusable code libraries and use them in our code.

Let's just check the workflow!

* Some super kind human has solved a problem. And thought it was a good idea to share her solution with the world.
* She `packages` her code according to the specification of the package manager.
* She publishes her package to the registry.
* And now the whole world can access it.
* You are an awesome developer. Code flows through your fingers as if a piano virtuoso is playing music. Each day you solve complex problems.  But you work smart as well. Before solving a problem, you ask yourself the question "Is this problem solved by any one else?".
* You look up the package manager registry. And you find the package that has been written by our kind lady. 
* And you hook it up as a dependency in your code.
* All is beautiful. There is peace & harmony!
* Two weeks later, someone reports an issue. Apparently it is urgent!
* You spend time trying to figure out what's wrong.
* Since you are smart, it doesn't take you long to understand that the problem lies within the code written by our kind lady.
* Now you have many choices. 
* You can fix locally the problem and move on with life.
* Or you can find some other library that solves the original problem correctly!
* Or you can ask our kind lady to fix the problem.
* Or You can fix the problem locally and tell the kind lady about the issue and how you had fixed it. 
* Now, she has choices.
* She can use your solution and fix the issue in her code.
* Or she can meditate and come up with a better solution.
* Everyone is happy! And there is peace & harmony again. All over. Life is beautiful!

As we can see with code reuse using a package manager, you form dependencies on other people's code. And that introduces a communication chain. Most npm packages are open source. They are hosted repositories on Github. Together with Github & it's issue system, this communication channel is very elegant. And hence you see the enormous amounts of reusable code published to npm. The ecosystem that has developed for JavaScript, with the introduction of node and npm in the last 7 years is a great accomplishment. 

One common thing i have observed among engineers/developers, they try to solve the same problem over and over again. Instead of stopping for a second and paying thought/attention to the problem at hand. Also they tend to have discussions and lengthy arguments. And these repeat. Engineers should have a toolbelt. Add stuff to the toolbelt. Choose the tool that is necessary for solving a problem and move on in life. 

