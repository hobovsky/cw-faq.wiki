- [Training and solving kata](#training-and-solving-kata)
  - Can I solve Codewars kata if I know nothing about programming? What do I do if the 8 kyus are all too hard for me?
  - How can I find the easiest challenges?
  - Should I create my solutions without using imports and libraries?
  - Is using an IDE/imports/library functions cheating?
  - ~~Is hardcoding cheating?~~
  - Is googling cheating?
  - ~~Are tests in this kata wrong?~~
  - I can see that my solution returns correct answers, but Codewars insists it returns `undefined`/`None`, why?
  - ~~My solutions fails a different test every time, why?~~
  - ~~My solution works locally but not on CW, why?~~
  - ~~How do I efficiently and reliably verify my solution locally?~~
  - ~~How do I see the input of the failed test?~~
  - ~~I have a good solution but tests are too demanding and it times out!~~
  - I solved a 5 kyu kata and got only 8 points, but docs say I should get 21, why?
  - ~~How can I compare time of my solution with other solutions?~~
  - ~~Can I publish my solutions to Github?~~
  - ~~How can I delete my solution I don't like?~~
- Content
  - ~~_"This task is pure math and has nothing to do with coding"_~~
- Authoring
- [Teaching](#teaching)
  - Can I create kata for my class?
  - Can I ask my students to create or translate kata?
  - Can I ask my students to solve kata?
- [Learning](#learning)
  - How do I learn programming/Python/algorithms quickly?
  - What should I learn if I want to get into data science/game development/AI?
  - ~~I need to solve my homework, please give me code.~~
  - ~~What is The Best Language/library/framework to Learn?~~
  - ~~What is a good beginner's tutorial for Python/JavaScript/Machine Learning?~~
- [General programming](#general-programming)
  - Please help me create/fix my e-Commerce site/a Discord bot/some other application!
- Community and Users
  - ~~How do I create a clan?~~
  - ~~How do I join a clan?~~
  - ~~How do I find my friend on Codewars?~~
  - ~~How can I participate in clan duels or other activities?~~
- [General Codewars](#general-codewars)
  - How to change my profile picture?
  - ~~I can't log in and keep getting redirected to the home page, why?~~

## Training and solving kata

### Can I solve Codewars kata if I know nothing about programming? What do I do if the 8 kyus are all too hard for me?

To solve even the easiest 8 kyu kata, you need to have some very basic knowledge about programming.

Codewars isn't designed to be a learning platform; it doesn't provide tutorials, courses, introductory articles about programming, or any other learning material. Codewars is meant to be a training platform that asks you to use the knowledge you already have or stimulates you to find the knowledge you might be missing.

Usually, the minimal amount of programming you need to know to train on Codewars kata is the things you can see in initial solution setups of the 8 kyu kata. In the vast majority of 8 kyu kata, their solution setup consists of a template of a single function you need to implement. This means that it's very helpful to know what functions are, how to create a function in your language, how functions are called, how functions accept inputs, what function arguments are, and how functions return results. Some other kata (but not many) may ask you to assign a value to a variable or to create a regular expression or a macro. In such cases, you need to know what variables are and how to use them, what regular expressions are, or what macros are.

You're expected to find and gain this knowledge by yourself as part of your learning plan, whether it's through school, a course, a bootcamp, or your own learning routine. You can also ask for help in the `#beginners` channel of the Codewars Discord server.

### How can I find the easiest challenges?

If you want to find the easiest Codewars challenges, you can use the [kata search page](https://www.codewars.com/kata/my-languages) and set your filter to `Difficulty: 8kyu, 7kyu` and sort by `Most Completed` ([link](https://www.codewars.com/kata/search/my-languages?q=&r%5B%5D=-8&r%5B%5D=-7&xids=completed&beta=false&order_by=total_completed%20desc)). The easiest kata tend to have the most completions.

### Should I create my solutions without using imports and libraries?

Generally, using imports and libraries is allowed and considered fair game on Codewars. The installed modules are available for anyone to use, allowing for efficient coding practices and leveraging existing solutions. In professional programming environments, it's common practice to utilize libraries rather than reinventing the wheel with every project. This approach promotes code reuse, accelerates development, and ensures the reliability of widely tested libraries.

However, it's essential to note that some kata may explicitly block the use of libraries. Additionally, using libraries that can manipulate or alter the tests is strictly prohibited. In such cases, it's important to adhere to the specific requirements outlined in the kata instructions to maintain fairness and integrity within the Codewars community.

### Is using an IDE/imports/library functions cheating?

Using an IDE, imports, or library functions is not considered cheating on Codewars. It's perfectly acceptable to work on your solutions locally in an IDE and then paste them into Codewars for submission. This practice allows you to take advantage of the features and conveniences offered by your preferred development environment while still participating in the Codewars challenges.

Similarly, using libraries in your solutions is generally acceptable, provided they are not explicitly blocked in the kata or used to tamper with the tests. Leveraging libraries allows you to access pre-built functionality, enhancing the efficiency and effectiveness of your code. However, it's crucial to adhere to the guidelines and restrictions outlined in each kata to maintain fairness and uphold the integrity of the Codewars platform. As long as you're utilizing these tools and resources within the boundaries of the rules, you're engaging in fair and legitimate problem-solving on Codewars.

### Is googling cheating?

Googling for functions, algorithms, papers, and pseudocode is not considered cheating on Codewars. Conducting research to find information that helps you understand concepts, implement algorithms, or solve problems is a natural part of the coding process. Utilizing online resources to expand your knowledge and find guidance is encouraged, as it can enhance your learning and problem-solving abilities.

However, it's essential to draw a clear line between legitimate research and dishonest cheating. Googling for ready-made code or solutions to Codewars kata with the intention of copying them is not permissible and violates the platform's rules. Using solutions obtained from the internet to gain points or bypass the challenges on Codewars is strictly prohibited and can result in penalties, including potential banning from the platform.

### I can see that my solution returns correct answers, but Codewars insists it returns `undefined`/`None`, why?

The most common reason for this issue is when your solution prints the answer to standard output instead of returning it from the solution function. Codewars tests require the answer to be returned, not printed. Refer to [this bullet point](https://docs.codewars.com/training/troubleshooting/#.print-vs-return) in the "Troubleshooting your solution" guide and the [Writing a solution](https://docs.codewars.com/training/training-example#writing-a-solution) section of the "How to train on a Codewars kata" guide for more information.

### I solved a 5 kyu kata and got only 8 points, but docs say I should get 21, why?

You may have confused [Honor Points](https://docs.codewars.com/gamification/honor#honor-points) with [Rank Score](https://docs.codewars.com/gamification/ranks#awarded-score). Solving a 5 kyu kata awards you 8 Honor Points and 21 Rank Score.

Codewars employs two distinct metrics and provides rewards accordingly: Honor Points and Rank Score. Moreover, ranks are tracked separately for each language and overall. Overall rank advancement is only possible through solving kata. Honor can be earned in various ways, such as solving kata, creating kata, translating, and more. This complexity can lead to confusion, particularly since Rank Score isn't visibly displayed on the Codewars website.

## Teaching

### Can I create kata for my class?

Everyone with sufficient privileges can create kata, and so can you. However, creating kata for a class can be challenging.

Currently, Codewars doesn't allow creating kata that would be "private" or accessible only to a selected group of users. As a consequence, every published kata becomes available to all users, becoming a part of the Codewars library of challenges, and thus must conform to [kata authoring guidelines](https://docs.codewars.com/authoring/guidelines/kata). Experience shows that if a teacher is not at least slightly experienced as a Codewars user or author, they can have trouble coming up with an idea for a kata that fits their course while also adhering to the requirements and standards of Codewars content.

Unfortunately, there's currently no ideal workaround for this issue, and no perfect method for teachers to provide their own kata to students other than creating high-quality kata that would be approved for the general library. One option is to create kata but not publish them, keeping them as drafts. However, the downside is that while users can train on draft kata, they cannot submit their solutions, and the solutions are not stored in the system.

### Can I ask my students to create or translate kata?

Everyone with sufficient privileges can create or translate kata, and so can your students. However, experience shows that it usually doesn't work well.

Every published kata and translation has to conform to [Codewars Content Authoring Guidelines](https://docs.codewars.com/authoring/guidelines). Each published kata and translation undergoes a thorough review by Codewars reviewers. It's very likely (but not necessary!) that content published by students will not meet the quality criteria required for Codewars kata. Consequently, their kata can be downvoted, retired, or simply never approved. Similarly, translations may receive numerous remarks and fix requests and may never get approved. Moreover, a sudden influx of many potentially low-quality kata or translations will impose a heavy burden on reviewers and content moderators.

If you want your students to create or translate Codewars kata, as their educator, you should ensure that they know how to create Codewars kata of acceptable quality. Make sure they understand the [guidelines](https://docs.codewars.com/authoring/guidelines), familiarize them with [authoring examples](https://www.codewars.com/collections/authoring-examples), and direct them to documentation on authoring in the desired language (for example, [Python](https://docs.codewars.com/languages/python/authoring) or [JavaScript](https://docs.codewars.com/languages/javascript/authoring)). Be prepared that despite a significant amount of effort, it's still possible that their kata or translations will not be accepted. Students should also be aware of the proper etiquette for publishing and working with beta kata, specifically that they should refrain from upvoting the kata of their colleagues to speed up the beta process for approval.

### Can I ask my students to solve kata?

Every Codewars user can solve any kata they like, and so can your students. However, experience shows that sometimes it can be tricky and lead in the wrong direction.

As an educator, you are responsible for introducing your students to the workings of Codewars, explaining how to [train on Codewars kata](https://docs.codewars.com/training/training-example), and [what to do when they encounter problems](https://docs.codewars.com/training/troubleshooting). Students need to know what is allowed and what is not, what constitutes cheating, and how to behave as part of the Codewars community. In particular, students must be aware that it is not allowed to submit solutions that are not their own or code they did not write. This includes code found on the internet and solutions they "worked on together." Submitting copied solutions is highly likely to result in loss of points or even a ban.

## Learning

### How do I learn programming/Python/algorithms quickly?

Check the roadmaps available at [roadmaps.sh](https://roadmap.sh/roadmaps) for some suggestions.

### What should I learn if I want to get into data science/game development/AI?

Check the roadmaps available at [roadmaps.sh](https://roadmap.sh/roadmaps) for some suggestions.

## General Programming

### Please help me create/fix my e-Commerce site/a Discord bot/some other application!

We are sorry, but we most probably do not know how and we may not be able to assist you with creating or fixing your e-Commerce site, Discord bot, or any other application.

Codewars is a community comprised mostly of learners, hobbyists, and individuals who enjoy coding. While some members may have professional experience, it's improbable that any of us specialize in Discord bots, Spring, Laravel, Maven, or any other specific topic you may require help with. You can post your question on the Codewars Discord by starting a dedicated thread in one of the general channels like `#java` or `#SQL`, or you can create a thread in the `#posts` section. However, for optimal results, we suggest seeking assistance on forums specifically tailored to your query, such as a Spring forum, PHP Discord server, or other programming communities like Stack Overflow or relevant subreddits.

## General Codewars

### How to change my profile picture?

Currently, the only option is to link your Codewars account with your GitHub account. Codewars will use your GitHub avatar as your profile picture.

Functionality to upload and use profile pictures is planned to be added directly to Codewars, but it's not available yet.