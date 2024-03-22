- [Training and solving kata](#training-and-solving-kata)
  - Can I solve Codewars kata if I know nothing about programming? What do I do if the 8 kyus are all too hard for me?
  - Should I create my solutions without using imports and libraries?
  - Is using an IDE/imports/library functions cheating?
  - Is googling cheating?
  - Are tests in this kata wrong?
  - I can see that my solution returns correct answers, but Codewars insists it returns `undefined`/`None`, why?
  - My solutions fails a different test every time, why?
  - My solution works locally but not on CW, why?
  - How do I efficiently and reliably verify my solution locally?
  - How do I see the input of the failed test?
  - I have a good solution but tests are too demanding and it times out!
  - I solved a 5 kyu kata and got only 8 points, but docs say I should get 21, why?
  - How can I compare time of my solution with other solutions?
  - Can I publish my solutions to Github?
  - How can I delete my solution I don't like?
- Content
  - _"This task is pure math and has nothing to do with coding"_
- Authoring
- [Teaching](#teaching)
  - [Can I create kata for my class?](#can-i-create-kata-for-my-class)
  - [Can I ask my students to create or translate kata?](#can-i-ask-my-students-to-create-or-translate-kata)
  - [Can I ask my students to solve kata?](#can-i-ask-my-students-to-solve-kata)
- General Programming
  - How do I learn programming/Python/algorithms quickly? 
  - I need to solve my homework, please give me code.
  - Please help me create/fix my e-Commerce site/a Discord bot/some other application!
  - What is The Best Language/library/framework to Learn?
  - What is a good beginner's tutorial for Python/JavaScript/Machine Learning?
  - What should I learn if I want to get into data science/game development/AI?
- Community and Users
  - How do I create a clan?
  - How do I join a clan?
  - How do I find my friend on Codewars?
  - How can I participate in clan duels or other activities?
- General Codewars
  - How to change my profile picture?
  - I can't log in and keep getting redirected to the home page, why?

## Training and solving kata

### Can I solve Codewars kata if I know nothing about programming? What do I do if the 8 kyus are all too hard for me?

To solve even the easiest, 8 kyu kata, you need to have some very basic knowledge about programming.

Codewars is not designed to be a learning platform: it does not provide tutorials, courses, introductory articles about programming, or any other learning material. Codewars is meant to be a _training_ platform which asks you to use the knowledge you already have, or stimulates you to find the knowledge you might be missing.

Usually, the minimal amount of programming you need to know to train on Codewars kata is the things which you can see in initial solution setups of the 8 kyu kata. In a vast majority of 8 kyu kata, their solution setup consists of a template of a single function you need to implement. This means that it is very helpful to know what are functions, how to create a function in your language, how functions are called, how functions accept inputs, what are function arguments, and how functions return results. Some other kata (but not many) may ask you to assign a value to a variable, or to create a regular expression, or a macro: in such cases, you need to know what are variables and how to use them, what are regular expressions, or macros.

You are expected to find and gain this knowledge by yourself, as a part of your learning plan: be it a school, a course, a bootcamp, or your own learning routine. You can also ask for help in the `#beginners` channel of Codewars Discord server. 

## Teaching

### Can I create kata for my class?

Everyone with sufficient privileges can create kata, and so can you. However, creating kata for a class can be difficult.

Currently, Codewars does not allow to create kata which would be "private", or accessible only to some selected group of users. As a consequence, every published kata becomes available to all users, becomes a part of the Codewars library of challenges, and as such has to conform to [kata authoring guidelines](https://docs.codewars.com/authoring/guidelines/kata). Experience shows that if a teacher is not at least a slightly experienced Codewars user or author, they can have problems coming up with an idea for a kata which would fit their course, and at the same time conform to requirements and standards of Codewars content.

Unfortunately, currently there is no good workaround for this problem, and no good method for teachers to provide their own kata to students other than creating good quality kata which would get approved into the general library. One possibility is to create kata but do not publish them, but keep as drafts. The downside is that while users can train on draft kata, they cannot submit their solutions, and the solutions do not get stored in the system.

### Can I ask my students to create or translate kata?

Everyone with sufficient privileges can create or translate kata, and so can your students. However, experience shows that it usually does not work well.

Every published kata and translation has to conform to [Codewars Content Authoring Guidelines](https://docs.codewars.com/authoring/guidelines). Every published kata and translation becomes a subject of a scrutinous review of Codewars reviewers, and it is very likely (but not necessary!) that content published by students will not meet quality criteria required for Codewars kata. As a result, their kata can be downvoted, retired, or just never approved. In a similar manner, translations can collect a lot of remarks and requests for fixes and never get approved. Additionally, a sudden surge of possibly many low quality kata or translations will create a lot of effort for reviewers and content moderators.

If you want your students to create or translate Codewars kata, you as their trainer should ensure that they know how to create Codewars kata of acceptable quality. Make sure they know the [guidelines](https://docs.codewars.com/authoring/guidelines), familiarize them with [authoring examples](https://www.codewars.com/collections/authoring-examples), and point them to documentation on authoring in the desired language (for example [Python](https://docs.codewars.com/languages/python/authoring) or [JavaScript](https://docs.codewars.com/languages/javascript/authoring)). Be prepared that despite of significant amount of effort it's still possible that their kata or translations will be not accepted. The students should also be aware what is the proper etiquette of publishing and working with beta kata, and specifically that they should refrain from upvoting kata of their colleagues to push them through the beta process to approval.

### Can I ask my students to solve kata?

Every Codewars user can solve any kata they like, and so can your students. However, experience shows that sometimes it can be tricky and go in a wrong direction.

As a trainer, you are responsible for introducing your students to mechanisms of Codewars, explaining them how to [train on Codewars kata](https://docs.codewars.com/training/training-example), and [what to do when they run into problems](https://docs.codewars.com/training/troubleshooting). Students need to know what is allowed and what is not, what is cheating, and how to behave as a part of the Codewars community. In particular, the students have to be aware that it's not allowed to submit not their own solutions and code they did not write, including code found on the Internet and solutions on which they "worked together". It is very likely that submitting copied solutions will make them lose their points or get them banned.