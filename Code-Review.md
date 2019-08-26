## Aim
Add value to System

You should add value to the maintainability/make it easy for the operations team to manage it. Ensure the exception handling is proper e.t.c.
Add value to people

The experiences/knowledge that you have gained should be transferred over to the people whose code you’re reviewing. Help them learn new things. (Share knowledge)
Add to best practices

Identity best practises. Look for a common pattern among the mistakes that you notice and add it to the best practices documentation.

## When
High Focus Time

New developer joins the team:- Sit with them/schedule meetings with them and do a code review. This would help them master the best practices faster. In the long run, they would be able to deliver work faster with very few changes being requested on their pull requests.

New methodology or technology change is being implemented.

Initial Stage of a project.

Normal Focus

Peer reviews during the sprint *. As early as possible:- This is when the code is fresh in the developer's mind and it’s the best time to do reviews.

## How
Pair Programming reviews

Fixing comments and directly discussing with developers. If the comment you want to give is too long, it might take the developer quite some time to understand what you meant, you could ask for a pair programming session to discuss it with them.
Steps

Check for complex methods and classes:-

Try to understand how easy they are to understand. If they are not easy to understand, you could think of a simpler way to do it.

One of the ways of catching that is checking the unit tests. Complex sections are usually not simple to test hence can be used as a tracer.

NB: If you let a very complex code be merged, it might be hard in the near future to maintain it and even harder when a different Engineer who didn’t write the code needs to modify that section of the codebase to get some work done, this would delay the development process.

Check the readability of code

Check everything mentioned in the what part

## What
Ensure that you look for the link to the story within the PR description and then ensure the task does what is described in the story.

### Engineering practices:

i. Broken builds

ii. Continuous Integration

### Architecture:

a. Frameworks choice

b. Communication with other systems

c. Testability

d. Components

e. Reuse

### Design:

a. Interactions between classes

b. Coupling and Cohesion. High cohesion is encouraged while the tight coupling is discouraged.

c. OOP principles

d. Unit Tests. How easy is it to unit test.

### Code

a. 4 Principles of simple design

  * Tests pass

  * Expresses intent (Principle of least astonishment/ element of least surprise).

  * No duplication (DRY)

  * Small

b. Basics

  * Formatting

  * Size

  * Complexity

  * New language features

  * Documentation and/or help files been updated

c. Scalability

d. Spelling, punctuation & grammar on user messages.

e. Check for inconsistencies. Check if the Engineer has implemented certain components in a different way from what has been being done/ trends in the codebase.

f. Code is in the right place.

g. Performance

  * No premature optimizations

  * Object creation in loops: Ensure there are no unnecessary objects created within loops.

  * Session usage:- Ensure there is no unnecessary usage of the session be cached is actually cached.

h. Security

i. Subtle bugs

j. Regulatory requirements, (The Wiki).

k. Unit tests

  Readability of unit tests.

l. Language-Specific standards

  * Object, Class, Methods

  * String

  * Creating and destroying objects

### Hotspots:

  a. Large classes.

  b. Complex methods.

  c. Large Components.

  d. Lots of dependencies: Remember in software engineer, high cohesion is encouraged because of the reasons here while the tight coupling is discouraged because of the reasons here.

## Anti-Patterns In Code Reviews
  * Nitpicking e.g white spaces, length of line e.t.c. Use automation to get rid of this.

  * Major design changes when the code works. Have periodic checks with team members during the design process.

  * Inconsistent feedback: Reviewers care about different things i.e Person A cares about formatting, Person B cares about performance, Person D cares about method names.

  * The same reviewer comes back with inconsistent problems. There needs to be a clear definition of what to look for in code reviews.

  * The Ghost Reviewer: Happens when you hear nothing back from the reviewer. When you give a review, you need to respond in a timely fashion(ASAP), the longer you take before reviewing someone’s code, the more difficult it is for the person to switch back into that code to make the changes. If you have implemented feedback, reach out to the reviewer to verify that it has been done.

  * Ping pong reviews: Reviewers requests a bunch of changes, you make the changes and the reviewer comes back with more changes, you make the changes and the reviewer comes back with more changes.

### NOTE
* Human reviewers should be doing what cannot be automated.
* Understand the constraints of your system.
* When it comes to knowledge sharing, the focus is not on finding reasons to reject the code but on how easy it is to understand the code and feedback on things you don’t understand so that it is made understandable.
* When you give a review at the end when the work is complete, focussing on low-level design/big architectural changes is not feasible. The design shouldn’t be done as part of the code review but as part of the development process e.g as an ongoing collaborative effort, having checkpoints with some senior person that the design is fine e.t.c. However, you should have a list of specific checks that you are looking for and when it meets the checks, it is good to go.
* Be constructive with your comments (Be nice). This helps make the code review process to be pleasant and to help people learn. When someone has done a good job, reward them.
* Make your feedback kind. Don’t command the author of a PR but give suggestive requests.
* As an author, you need to respond in a timely fashion. Respond to comments (using emojis and text when necessary e.g when responding to questions).

CONCLUSION:- THE GOAL IS TO TRY TO MAKE SURE THE CODE IS GOOD ENOUGH TO GO INTO PRODUCTION, THE GOAL IS TO TRY TO MAKE THE CODE GET INTO PRODUCTION NOT TO STOP IT.

References:

Chart from Whimsical
4 Rules of Simple Design by Nicole Bekkers
Software Engineering, A programming Approach by Addison Wesley ( Section of cohesion and coupling).
Code Review Best Practices by Trisha Gee, Developer Advocate for JetBrains.