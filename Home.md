Welcome to the TeachProgrammingTestFirst wiki!

This wiki is dedicated to the ideas around teaching programming to beginners by using a test-first or a test-driven approach. 

# Note from the Initiator

Hi! I am Alex Bolboaca, I am a 44 years old polyglot software developer, consultant, coach, trainer, and author, currently serving also as the CTO of Mozaic Works. 

I have been looking throughout my career for ideas and practices that would make software developers happier and more productive. I have come to the conclusion that the main way to achieve this goal is to teach developers much earlier about techniques that improve flow and reduce mistakes. The fundamental technique that we have at this point to achieve these goals is Test Driven Development (TDD).

TDD has a mixed reputation within the industry. A small number of people who have practised this technique for years swear by its benefits. Yet much of the research has produced mixed results. Moreover, many programmers have not heard about TDD, or actively resist using it.

I believe that the benefits of TDD are quite obvious: fast feedback, a continuous cycle of improvement, and building on top of solid ground because all the code written is covered by tests. The people who practiced TDD for a long time will quickly confess to these benefits and the positive influence they have on their code and well-being. 

But the same people immediately admit the main challenges of adopting TDD: it requires a different mindset that we're used to as programmers. The way we learn programming has always been through pushing us to find the solution to a given problem. TDD requires us to analyze a problem, split it into smaller parts, solve them in a cycle, keep improving the code while we're at it, and trusting that we will reach a good solution at the end. 

I believe therefore that the reason why the research is inconclusive regarding TDD is because it is ignoring the long time necessary for this mindset change. Again and again research results are contrary to the daily experiences of those people who have made TDD their own. And while it makes sense to look at the big picture from a research perspective, I don't find it as a good avenue for my goal to improve software development. I'd rather look at the people who are achieving results with TDD and learn from them.

So here's a wild idea: if TDD requires a mindset change for people who already know programming, what if we taught programming by using TDD? After all, the TDD cycles are similar to the learning process - partially because TDD is a learning process. Beginners in programming would believe that TDD is part of programming, like many experienced TDDers keep saying. Programming constructs could be introduced organically, like they appeared: to solve various problems, most of them related to code duplication. In addition, we could train the design sense developers so much need in order to produce software designs that serve their products better.

Well, I have done a few experiments around these ideas and the results were very promising. These experiments were limited in time and scope, and were performed empirically rather than scientifically, but I believe there are enough interesting observations to deserve more study. 

I am of course wary of the possible ramifications of this way of teaching programming. One clear consequence relates to the limits in applicability of TDD, which we need to take into consideration. It is clearly the case that TDD is not the best fit for creating new algorithms. I wouldn't expect a cryptography expert to test-drive a new encryption algorithm, or a data structures expert to test-drive a higher performance sorting algorithm. These domains require other approaches. But the converse is also true: most people who know programming work in software development, writing code that needs to work and be maintained for long periods of time, while using off-the-shelf algorithms, yet we still teach them TDD as a separate mechanic from programming. 

I will end with this: it is my hope that more people would repeat these experiments in a more scientific manner and report on their results in a proper scientific manner. While I am open to supporting these approaches, I lack the necessary skills and time to perform these experiments on my own. I have decided to open up this wiki so that we can discuss the merits and critique of this learning approach, in the hope that we can all learn from it.

Thank you,
Alex Bolboaca

# Observations and Experiments

Alex Bolboaca has made a few experiments teaching programming to beginners by using a test-first / test-driven approach. The experiment went as follows:

* Sit / stand side by side with the student
* Explain the minimal syntax for writing a unit test, and setting up the harness
* Pick a simple problem to solve
* Write a first test as an example to the student
* Ask the student to write the code that would make the test pass in any way they find natural. This code is typically not syntactically correct, since they know too little about the syntax to write it properly - but that's fine
* Discuss the differences between the natural language and the programming language syntax
* Run the test repeatedly after each change in the code. Sometimes the code doesn't compile, otherwise the test doesn't pass - and explain that it's fine
* When the test passes, celebrate
* Add more tests or
* Look at the code and see if any improvements can be suggested

We look for two types of improvements, inspired by the four elements of simple design described by Kent Beck:

* improve names: it's fine to use one-letter names or random names in the beginning, but once the tests pass we can discuss about slight improvements of names. We just strive for a small improvement, not for finding the best names
* notice and remove duplication: we look at code patterns that repeat and discuss ways to remove duplication. 

Removing duplication leads to a purposeful introduction of programming language constructs to the student. For example: 

* if a hard-coded number repeats multiple times, we introduce the concept of constant
* if a few lines of code repeat multiple times, we introduce cycles or functions
* if a few functions use the same data, we introduce objects
etc.

The result of the experiments have been promising:

* students are actively engaged with the learning process
* writing the tests and the natural language version reduces the fear of failure
* the programming language constructs are introduced naturally, with a clear purpose, and they make sense to the student
* the tests provide a great safety net allowing the natural mistakes of learning to be limited in time and scope

Some of the possible challenges have proven to be less difficult than expected:

* writing tests requires less knowledge of the language than writing code, so it's actually quite easy for beginners to copy a test sample and make small adjustments
* students find the test-first approach natural, since they don't know another approach

It is important to clarify that these have been very limited experiments in scope and size (probably around 5 people), and have been performed empirically. 