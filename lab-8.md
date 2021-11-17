# Lab 8

## Due Date

Friday November 12 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of Automated Testing.  Software testing is a huge subject, and should really be its own course (or multiple courses!).  Learning to write good test cases, and more, learning to write testable code, takes a lot of practice. It takes experience to understand many of the ways that software can fail, and how to defend against it.

Testing helps a large community of developers (or even a single developer) keep a piece of software evolving in the right direction.  Without tests, it's easy to break existing code, introduce unexpected bugs, or ignore important edge cases.  At first, testing our software manually seems feasible.  However, manual approaches quickly break down as the software grows in size and complexity.

**NOTE: I highly recommend watching this week's video lectures before you start this lab.**

This lab will help you learn to work with and set up the following:

- general concepts and terminology of software testing
- unit testing and integration testing

For this lab you will are asked to work on your SSG project.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Choose and Set Up a Testing Framework

Begin by doing some research to choose a testing framework to use in your project.  Sometimes the language or libraries you use will dictate an obvious choice.  Other times you need to decide among a series of options.  For this lab, I would recommend that you choose the most obvious/popular choice for your language/platform.  This will help you find examples, documentation, and StackOverflow responses to questions you might also have.

Here are some suggested resources for picking your testing framework:

* Node.js: use one of Jest, Mocha, etc. see [The Best Testing Tools for Node.js](https://developer.okta.com/blog/2020/01/27/best-nodejs-testing-tools)
* Python: use one of pytest, nose, unittest, etc. see [Getting Stated with Testing in Python](https://realpython.com/python-testing/)
* Java: JUnit is probably the most popular, but you can try something else if you want, see [Modern Best Practices for Testing in Java](https://phauer.com/2019/modern-best-practices-testing-java/)
* C#: use one of xUnit, NUnit, MSTest, etc. see [Testing in .NET](https://docs.microsoft.com/en-us/dotnet/core/testing/)
* Go: use the standard library's `testing` package, and/or add Testify for assertions, etc. see [Exploring the landscape of Go testing frameworks](https://bmuschko.com/blog/go-testing-frameworks/)

Once you have made your choice, **create a `testing` branch and set up your framework**.  Read the documentation for your chosen framework.  You might also find it helpful to look at other open source projects that are similar to your project and use this framework.

When you are able to run the test framework in your project, commit your work to the `testing` branch and proceed to the next step.

## Step 2: Write Your First Test

Choose the simplest area of your code that you can to begin testing.  I would recommend choosing a basic function or method that you can use to write unit tests.  Follow the guidelines for your chosen testing framework to add a new test file for this function and add some test cases.

In your test cases, consider the following:

- If the function accepts multiple arguments, create separate test cases for the various combinations of arguments.  For example, if the function accepts a string and an optional boolean, you should have a test case for a string being passed *with* the boolean argument, and another for the case that it is omitted.
- Consider the code paths through your function.  Do you have any conditionals (`if` statements, ternary operators, etc.)?  If so, make sure you write test cases that cover all pathways through your code.  Typically this means passing different types of data to the function, result in specific choices being made within the function's implementation.
- Consider the possible "good" values your function might accept.  If it takes a number, what does a valid number look like?  Write cases for these "good" values.  Try not to repeat the same code over and over again (e.g., don't write a test for 7, 8, and 9, since they all do essentially the same thing).
- Consider the possible "bad" values your function might encounter.  If you accept a reference to an object, what happens if you get `null` instead?  If you accept an array, what happens if the array is empty?  If you accept a string, what happens if it is empty?  What happens if properties are missing on an object?  Try to think like a pessimist and consider all the ways the world might conspire to break your function.
- Consider the proper return type of your function (if any).  Given a particular set of input, what do you expect to get back?  Write test cases that cover all possible "good" return values.
- Consider any extreme error cases.  For example, does your function `throw` in certain conditions?  Write test cases that cause it to throw, and check that it did.  Make sure your function fails in the way you expect.

Even a small function will often have a half-dozen or more test cases that are necessary in order to prove that it works as expected.  Try not to go overboard and write too much testing code; but find a balance, such that you know your function works for the cases you've considered.

Run your test runner and make sure that your test is executed.  Did any tests fail?  Fix the tests or code (or both) so that things work as you expect.  Do no tests fail?  Try changing your function to confirm that the tests do in fact fail when things break.

After you are satisfied that things work, run your tests one last time to make sure everything passes, then commit your work to the `testing` branch and proceed to the next step.

## Step 2b: (Optional) Test Runner Improvements

Running your tests can become tedious if you have to always run every test.  What if you are working on a particular file/function, and want to run a single test over and over again while you fix a bug?

Find a way to run a single test or test file.

Find a way to have your test runner ***watch*** for changes and run tests automatically when the test or source code is updated.

Document how to do both of these in your `CONTRIBUTING.md` file.

## Step 3: Test the Core of your SSG

Your SSG is designed to read text files and produce HTML.  You should write at least one test that takes a simple piece of text and runs it through your parser, producing HTML output.  One way to look at this kind of test is: given input `A`, calling function `f(A)` should produce output `B`. We can write lots of little tests like this, once we get the hang of it, in order to test various edge cases (e.g., text with a title, text with a paragraph, text with no title, ...).

Writing this test might require you to restructure your existing code: your program is currently designed to be run as a CLI tool, manually by a person.  However, when we write tests, we usually want to work with classes, objects, or functions automatically in code.  If you write your code so that it is broken up into functions/classes that can be included in your tests, it makes it easier to write tests.  For example, instead of working directly with the CLI parser, you might use the functions that parse and generate HTML directly in your tests.

A central question that good developers ask of their code is, "How will I test this?"  Often the answer requires refactoring in order to break up large pieces of code and expose the bits that we need to access in tests.

Remember: tests should be small.  Don't write a test that tests ***everything***.  Slowly work toward testing everything by testing all the little things one by one.  Eventually you'll have covered everything.

## Step 4. Update Developer Docs to Include Testing Details

Update your project's `CONTRIBUTING.md` file to include information about running your test framework and how you want people to organize and write tests in your project.  The easier you make it for developers to include tests, the more likely it is that they will.

## Step 5: (Optional) Add Code Coverage Analysis

It's important to make sure that you are including test cases for as many code paths as possible.  However, how do you know when you're done?  How many test cases are enough? 10? 100? 1000!?

The truth is "it depends."  Instead of guessing we need a way to analyze our tests and implementation code, and determine how much coverage we have; that is: how much of our implementation is being executed during our test run, and more importantly, which parts are being missed?  If we know the lines that are being missed, writing a test to add coverage is often fairly trivial (e.g., an `if-else` block that checks for a variable being `true` or `false` might only require us to pass `false` as an argument).

Research a code coverage approach for your chosen testing framework.  There isn't one way to do this for all programming languages, so you'll need to find the appropriate tools to use and integrate with your project.  You should be able to run a script or command and have a coverage report generated for you.  This might be plain text or an HTML file or something else.  Typically we do **not** include this report in git (i.e., add a [`.gitignore` file](https://git-scm.com/docs/gitignore) and include the filename(s) or folder(s) to exclude), since the coverage information is generated.

When you are able to run your coverage command/script and generate a report, determine if there are any obvious test cases you should add for your two test cases above.  Did you miss any code paths?  Are any lines of code being missed?

## Step 6: Merge testing to master

When you're done, **squash and merge** your `testing` branch into your main branch.  This means doing something like the following:

```sh
# switch to the testing branch
$ git checkout testing
# do an interactive rebase on master and squash your commits into a single commit
$ git rebase master -i
# switch over to the master branch 
$ git checkout master
# merge the testing branch into master doing a fast-forward merge (no merge commit)
$ git merge --ff-only testing
# push this new work up to GitHub
$ git push origin master
```

Once you have confirmed that all of your testing code and tests have been included on your project's `master` branch on GitHub, you can proceed to the next step.

## Step 7: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which testing framework/tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did you learn while writing your test cases?  Did you have any "aha!" moments or get stuck?
- Did your tests uncover any interesting bugs or edge cases?
- What did you learn from this process?  Had you ever done testing before?  Do you think you'll do testing on projects in the future?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Testing commit |
|---------------|-------------------------|----------------|
| Roman Rezinkin | [Blog](https://dev.to/romanrezinkin/dps909-lab-8-4mbe) | [4b18e4b](https://github.com/roman-rezinkin/RomanStaticSG/commit/4b18e4bfd774d86cb099070c693fb9c590ac2c4a) |
| Tuan Phong Nguyen| https://blog.andrewnt.dev/post/osd-600-lab-8 | [706edbc1](https://github.com/Andrewnt219/paper-csharp/commit/706edbc10a7952b1a277498c0690e5e39c71e2ca) |
| Minsu Kim | [https://dev.to/mkim219/unit-test-for-ssg-1370](https://dev.to/mkim219/unit-test-for-ssg-1370) | [commit](https://github.com/mkim219/kimchi-ssg/commits/main) |
| Ahmad Rokay | https://dev.to/ar/testing-lab-8-3nnc | [4e9d7040](https://github.com/a-rokay/static-site-generator/commit/4e9d70406af23cad7f8a0a1b3fb2e76c9b2cc812)
| Gustavo Tavares       | https://dev.to/gmotgit/osd600-lab08-42cb      | [adcdedea](https://github.com/GMOTGIT/GMOT-SSG/commit/adcdedeabe68090dc5db83abf63c3439fe736d95) |
| Chi Kien Nguyen | https://dev.to/kiennguyenchi/catch2-testing-framework-2cdg | [commit](https://github.com/kiennguyenchi/potato-generator/commit/b2b5321ccf4ec40e7a14506bd15a348dfd27e8dc) |
| Joshua Li | https://dev.to/jli/adding-tests-to-lennah-540m | [1772302](https://github.com/joshuali7536/LennahSSG/commit/17723028f33b92addf46e0d29fe9c1130b254590)
| Thanh Cong Van | https://dev.to/tcvan0707/osd600-lab-8-3l64 | [66c2731](https://github.com/tcvan0707/txt2html/commit/66c2731facebb34d176acd672ca7b0cdbe9721ce) |
| Anatoliy Serputov | https://medium.com/@aserputov/testing-33fb753be08d | [d96546](https://github.com/aserputov/QckStaticSiteGenerator/commit/d965466901a8183141c3df5dafde0c660d32783c) |
| Hung Nguyen | https://dev.to/nguyenhung15913/testing-for-static-site-generator-2jbo | [b066241](https://github.com/nguyenhung15913/OSD600-SSG/commit/b06624171f7729c43d1b66bbc08ba51382bc4e32) |
| Kunwarvir Dhillon | https://dev.to/dhillonks/unit-testing-with-jest-77m | [3d3d110](https://github.com/dhillonks/cli-ssg/commit/3d3d1100350d885a5074a96e9757fa527fcb11c9) |
| Andre Willomitzer | https://dev.to/andrewillomitzer/jest-execution-testing-automated-setup-502k | [7d1f038](https://github.com/AndreWillomitzer/textToHTML_V2/commit/7d1f0382cd7afa4c1ed6b316349afefc07e3c287) | 
| Xiongye Jiang| https://dev.to/derekjxy/testing-in-javascript-46ao| [[025d9a8](https://github.com/DerekJxy/My-First-SSG/commit/025d9a811543a3184f5c44d58809c25cb897f804)], [[Update CONTRIBUTING](https://github.com/DerekJxy/My-First-SSG/commit/9a491ba439ae5f7a5e216804b920da08ee695fdd)]|
| Kevan Yang | https://dev.to/pandanoxes/lab-8-add-testing-jest-3def| [2ca3d50](https://github.com/Kevan-Y/text-ssg/commit/2ca3d50f599b95620c1d28782fac9af9275746b8) |
| Tuan Thanh Tan | https://dev.to/tuanthanh2067/adding-tests-for-my-static-site-generator-using-jest-2gpc | [8ab2da](https://github.com/tuanthanh2067/cv-ssg/commit/8ab2da62aa8f37e1b3f32fffb2e98e28d79d0175) |
| Oliver Pham | https://dev.to/oliverpham/how-i-set-up-testing-for-my-python-project-5c13 | [5a5590a](https://github.com/oliver-pham/silkie/commit/5a5590afbdaa88353c035c00648d9bf64b8a6277) |
| Irene Park | https://dev.to/irenejoeunpark/unit-testing-using-junit-5bio | [cb9a626](https://github.com/irenejoeunpark/ssgApplication/commit/cb9a626175fc794451de6f73ab8dd8283dc2a019) |
| Japneet Singh Kalra | https://dev.to/japneetsingh035/adding-testing-integration-in-swift-using-xctest-5cb5 |[6b87fc](https://github.com/japneetsingh035/ModernSSG/commit/6b87fcac8282bd2c83b9bc1190d3c5fa6bf0fbfd) |
| Leyang Yu | https://dev.to/lyu4321/testing-using-jest-3ok1 | [b9b9d81](https://github.com/lyu4321/jellybean/commit/b9b9d8199a81d4872f202f5042e17b8baf4a5980) |
| Minh Quan Nguyen | https://dev.to/mqnguyen/automated-testing-with-jest-4745 | [2bf6d27](https://github.com/mqnguyen5/mini-ssg/commit/2bf6d2758ff7a796757378a16238d26ba521314e) |
|Gus McCallum | [Blog Post](https://dev.to/gusmccallum/testing-20fp) | [Commit](https://github.com/gusmccallum/GAS-ssg/commit/611cd5e14bd29126e52b0c0558992085b02ab552) |
| Le Minh Pham | [Blog Post](https://medium.com/@lmpham1/dps909-integrate-automated-testing-tool-into-my-ssg-70e7baaf180a) | [Commit](https://github.com/lmpham1/cool_ssg_generator/commit/e4d7ec77a2628f0dbf22ae0323379f44e32a0ce4) |
| Francesco Menghi | https://dev.to/menghif/code-testing-with-jest-3b4h | [b5ed6ec](https://github.com/menghif/dodo-SSG/commit/b5ed6ec638b18f0bf3a4390200dbcb0928104b90) |
| Roxanne Lee | https://medium.com/@Roxanne.Lee/code-tests-31e68754ef9a | [c580bd3](https://github.com/rclee91/SiteGen/commit/c580bd3) |
| Vivian Vu | https://dev.to/vivianvu/osd600-adding-testing-tool-m7e | [6313fab](https://github.com/hlavu/my-ssg/commit/6313fab04be683ee135b2f5caa4f94da75280c92) |
| Minh Hang Nguyen | https://dev.to/minhhang107/add-testing-to-ssg-1d58 | [ed65ee9](https://github.com/minhhang107/mh-ssg/commit/ed65ee92b36ccefa29d987263157006dcc6d68ad) |
| Amasia Nalbandian | [blog](https://dev.to/amasianalbandian/how-to-test-your-code-without-testing-your-patience-2bi2) | [c9cd868](https://github.com/AmasiaNalbandian/static-site-generator/commit/c9cd86874a34b4d43856c2dc8c9e494b4c06c20c) |
| Andrew Tassone | https://dev.to/drew5494/adding-google-test-the-great-site-generator-53l9 | [4988926](https://github.com/drew5494/the-great-site-generator/commit/e12b58fe1bcbf3e7977e3efd753a6bcf6f9b4810) |
| Mizuho Okimoto | https://dev.to/okimotomizuho/test-my-static-site-generator-with-jest-4o4f | [e6519eb](https://github.com/MizuhoOkimoto/pajama-ssg/commit/e6519eb1dd2d781bb8e09eb2d636ec7dc71c6f76) |
| Tue Nguyen | https://dev.to/tuenguyen2911_67/testing-my-application-4j6 | [d713635](https://github.com/TueNguyen2911/tue-1st-ssg/commit/d713635029d57c921c36a9f086dc4af3cdfbcd01) |
| Ritik Bheda | https://dev.to/ritikbheda/adding-testing-3b09 | [commit](https://github.com/ritikbheda/commandline-ssg/commit/f5e0fc03c997e68ffbc2e8ccda00a1dfaf5da000) |
| Trang Nguyen | https://tracy016.medium.com/osd600-unit-testing-47877e240154 | [4b18e4b](https://github.com/trangntt-016/static-site-generator/commit/c5f1b96aa22ed3dcc3c464654a5c75752a456f6c) |
| Andrei Batomunkuev | https://medium.com/@andreibatomunkuev/automated-testing-c2e02d82335c | [ba6acaf](https://github.com/abatomunkuev/static_site_generator/commit/ba6acaf97c4334e37bd76e266465d29b053345a9), [6af8131](https://github.com/abatomunkuev/static_site_generator/commit/6af81314356c89be70ec0d9c889f459dc1957d36)|
|Tengzhen Zhao |  https://dev.to/yodacanada/lab8-manage-project-complexity-through-the-use-of-automated-testing-1hka |  [664a896](https://github.com/Yoda-Canada/Magic-SSG/commit/664a896f47dbe66a6b1be896291fa42edbeac84c) |
|Duc Bui Manh |  https://medium.com/@manhducdkcb/have-fun-writing-tests-in-typescript-788af8452a80 |  [816d9a7](https://github.com/DukeManh/OSD_SSG/commit/816d9a7965bcc7bf3a03c4be833baf1e41cc3715) |
| Diana Belokon | [Blog](https://dev.to/belokond/glazed-donut-unit-testing-2dk4) | [Commit](https://github.com/dbelokon/glazed-donut/commit/5a78700ba0a105027748b5f4945fcdf6a617db58) |
| Emily Phan | [Blog](https://dev.to/hphan9/writing-tests-for-cli-tool-3p6b) | [Commit](https://github.com/hphan9/shinny-ssg/commit/23c766a759bc52f1889d78c578da2b29cbb0a248)|
| Gerardo Enrique Arriaga Rendon | [Testing yassgy](https://dev.to/jerryhue/testing-yassgy-5em6) | [e9e2465](https://github.com/JerryHue/yassgy/commit/e9e2465e297c75105e534130ead7f8cbf4d826c5) |
| Suhhee Kim | [Creating test plan](https://dev.to/suhhee1011/creating-test-plan-169b) | [test plan created](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/350b2d58b029b34d1257676c38e4db34ea91acc5), [contribuion.md file updated](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/ada021d77f17b5554dfe9794eb8e6f56cbe6b61a) |
Jun Song | [Test plan](https://dev.to/juuuuuuun/one-of-the-most-difficult-lab-5077) | [Commit](https://github.com/juuuuuuun/jun-ssg/commit/5236cd2869d3adc06607473781365ec642e02a3e) |
| Alex Romanova | [Blog](https://dev.to/sirinoks/testing-is-fun-o-122j) | [PR](https://github.com/sirinoks/SSGNode/pull/33) |
| Qiwen Yu | [Blog](https://dev.to/qiwenyu/add-tests-to-project-1bbg) | [8c864d9](https://github.com/Qiwen-Yu/TextHTMLPress/commit/8c864d903654f324f792435fc7d75d7318cf935d) |
| Eugene Chung |[Blog](https://ycechung-opensource.blogspot.com/2021/11/lab-8-jest-enough.html) | [3217316](https://github.com/ycechungAI/cmd-ssg/commit/32173162c6ae16ae9bd0b4e116e81dff5fdbce72) |
| Jiyun Jung |[Blog](https://dev.to/jjung99/writing-a-tester-code-41jo) | [85a497b](85a497bf59a7332c66c419c560ad9560c6924e32) |
| Luigi Zaccagnini |[Creating Tests for Octo](https://dev.to/luigizaccagnini/creating-tests-for-octo-2okg) | [a7d32dc](https://github.com/LuigiZaccagnini/octo/commit/a7d32dc5ee4fb7095806c2887bbd8198ad67847e) |
|James Mai | [Blog](https://dev.to/beamazedvariable/lab-8-testing--25b0) | [Commit](https://github.com/BeAmazedVariable/TS-SSG/commit/ac554fce3ce55aa715851635e6bf7871f12b4b31)