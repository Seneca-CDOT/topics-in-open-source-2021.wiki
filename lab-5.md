# Lab 5

## Due Date

Friday October 15 by Midnight.

## Overview

This week we are going to practice rewriting git history.  We're also going to give our SSG project a bit of a clean-up, and start to refactor the code.

This lab will help you practice the following:

- creating branches to work on evolving your code
- refactoring existing code to make it easier to read, easier to maintain, and more modular
- using `git rebase` to rewrite history on a branch
- using `git commit --amend` to add things to a previous commit and update a commit message
- using `git merge`

**NOTE:** it is highly recommended that you watch this week's video on git rebasing before you start this lab.

# Refactoring

As code evolves and grows new features, the complexity of the code often grows with it.  We add features and in doing so we are forced to create new code paths, functions, classes, etc.  It's easy to start losing control of the code.

This process of quickly extending software without managing the quality of the code is known as **technical debt**.  Just as we must borrow in order to buy a home, writing large software projects typically involves taking on debt, as we merge code that is good enough, but could be better if we had more time.  Eventually, we'll need to pay down this technical debt, and fix our code, or risk going bankrupt!

## Understanding Refactoring

Refactoring is a technique for improving the structure and maintainability of your code *without altering its behaviour*.  We aren't adding new features or fixing bugs; we're improving the quality of the code itself.

Let's walk through a simple example of how we might refactor some code.  Imagine the following program in `file.js`, which defines, analyzes, and prints some data:

```js
// age group 0-19
let total1 = 15 + 16 + 17;
let average1 = (15 + 16 + 17) / 3;
console.log(`Case data for population age group 0-19: total=${total1} average=${average1}`);

// age group 20-39
let total2 = 56 + 2 + 67;
let average2 = (56 + 2 + 67) / 3;
console.log(`Case data for population age group 20-39: total=${total2} average=${average2}`);
``` 

Running our program produces the following output:

```sh
$ node file.js
Case data for population age group 0-19: total=48 average=16
Case data for population age group 20-39: total=125 average=41.666666666666664
```

The program works, but the code is not as good as it could be.  For one thing, we've copy/pasted some code in order to go quickly, and our variable names are really bad.  When we need to add some additional age groups, doing more "copy/paste" programming is only going to make things worse.

We really want to make this code easier to work with, easier to understand, and easier to extend.  Our goal is to keep the output the same, but improve the readability, maintainability, and structure of the code.

## Improving Code through Refactoring

There are [all kinds of common refactoring patterns](https://refactoring.com/catalog/) we could use, but let's focus on a couple of obvious improvements.

First, we're repeating code, which is going to make it harder to change or maintain (i.e., if we find a bug in one spot, we have to remember to go and fix it in all the other copy/pasted versions).  It would be nice if we could reduce the amount of duplication we're seeing.  

Second, our variable naming is terrible, and it's taking too long to figure out what each line is doing.

Let's refactor and improve our code by:

1. [extracting functions](https://refactoring.com/catalog/extractFunction.html)
1. [extracting classes](https://refactoring.com/catalog/extractClass.html) to avoid duplication;
1. [renaming variables](https://refactoring.com/catalog/renameVariable.html)
1. splitting the code into multiple files

### Step 1: Refactoring with Git, Creating a Refactoring Branch

Because we'll be making significant changes to our code, we want to be careful not to break our current, working program.  It might not be pretty, but at least it works!

Let's move our development off of the `main` branch (substitute `master` if that is your default branch) and create a separate and isolated `refactoring` branch:

```sh
# Make sure we have everything from GitHub in our local repo before we start
git checkout main
git pull origin main
# Create a new topic branch off of main
git checkout -b refactoring main
```

Now we can commit changes as we go without fear of destroying our current program.  If at any time we need to quickly re-run our working program, we can `git checkout main` and everything will still be there.

### Step 2: Extracting a Function

Our program is calculating averages in multiple places and repeating the same code each time.  This is error prone, since we could make a mistake in one of the calculations.  Also, it's impossible to test our program's logic without manually testing every single instance of our average calculation (e.g., two of them could work, but a third could be wrong).

Let's *extract* the `average` functionality into its own function, which we can call in multiple places:

```js
// Calculate the average for a set of numbers
function average(...numbers) {
  let total = 0;
  let count = numbers.length;
  for(let i = 0; i < count; i++) {
    total += numbers[i];
  }
  return total / count;
}

// age group 0-19
let total1 = 15 + 16 + 17;
let average1 = average(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${total1} average=${average1}`);

// age group 20-39
let total2 = 56 + 2 + 67;
let average2 = average(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${total2} average=${average2}`);
``` 

This is getting better.  Instead of repeating our average calculation over and over, we're now able to do it once in a single function.  The name of the function helps us understand its purpose, and if we get the calculation right, it will work perfectly every time we call it.

After testing that everything still works, we commit to our `refactoring` branch:

```sh
$ git add file.js
$ git commit -m "Extract average() function"
```

### Step 3: Extracting a Second Function

Our first refactoring step revealed that we're actually repeating ourselves in multiple places: our `average()` function requires a `total`, which we also need to calculate for each age group.

Luckily, we've already written the code for calculating a total, and can *extract* that too into a reusable function, which will simplify our `average()` implementation as well:

```js
// Calculate the total for a set of numbers
function sum(...numbers) {
  let total = 0;
  let count = numbers.length;
  for(let i = 0; i < count; i++) {
    total += numbers[i];
  }
  return total;
}

// Calculate the average for a set of numbers
function average(...numbers) {
  return sum(...numbers) / numbers.length;
}

// age group 0-19
let total1 = sum(15, 16, 17);
let average1 = average(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${total1} average=${average1}`);

// age group 20-39
let total2 = sum(56, 2, 67);
let average2 = average(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${total2} average=${average2}`);
```

This is even better.  We only have a single function for calculating totals and averages, and once we know they work, they will work everywhere.  If we find a bug in one of them, we can fix it once, and it will be fixed for the whole program.

After testing that everything still works, we commit to our `refactoring` branch a second time:

```sh
$ git add file.js
$ git commit -m "Extract sum() function, refactor average() to re-use sum()"
```

### Step 3: Extracting a Class

One of the things we're noticing about the code is that the total and average are closely connected: we end needing one to calculate the other, and we're having to type the same data over and over again.  Every time we type the same thing, or copy/paste code, it feels like it's too easy to make mistake.  It seems like this data is really part of something larger, and it might make more sense to combine it together into a single class:

```js
class Data {
  constructor(...numbers) {
    this.numbers = numbers;
  }

  // Calculate the total for the set of numbers
  sum() {
    let numbers = this.numbers;
    let total = 0;
    let count = numbers.length;
    for(let i = 0; i < count; i++) {
      total += numbers[i];
    }
    return total;
  }      

  // Calculate the average for the set of numbers
  average() {
    return this.sum() / this.numbers.length;
  }
}

// age group 0-19
let data1 = new Data(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${data1.sum()} average=${data1.average()}`);

// age group 20-39
let data2 = new Data(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${data2.sum()} average=${data2.average()}`);
```

This is great.  We've cut in half the number of times we have to enter the lists of data, which reduces the chances we make a mistake.  Now we're encapsulating our data in a single object that can manage the analysis without knowledge of the rest of the program.

After testing that everything still works, we commit to our `refactoring` branch a third time:

```sh
$ git add file.js
$ git commit -m "Refactor sum() and average() into a Data class"
```

### Step 3: Code Splitting

Our program isn't huge, but it's getting a bit larger than it needs to be.  Our new `Data` class is really something separate from our main program.  We decide to break our `file.js` into two files: our main program in `index.js`; and our `Data` class in `data.js`:

#### `data.js`

```js
class Data {
  constructor(...numbers) {
    this.numbers = numbers;
  }

  // Calculate the total for the set of numbers
  sum() {
    let numbers = this.numbers;
    let total = 0;
    let count = numbers.length;
    for(let i = 0; i < count; i++) {
      total += numbers[i];
    }
    return total;
  }      

  // Calculate the average for the set of numbers
  average() {
    return this.sum() / this.numbers.length;
  }
}

// Export our Data class
module.exports.Data = Data;
```

#### `index.js`

We need to rename `file.js` to `index.js` in git:

```sh
$ git mv file.js index.js
```

Now we can update its contents:

```js
// Import our Data class
const { Data } = require('./data');

// age group 0-19
let data1 = new Data(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${data1.sum()} average=${data1.average()}`);

// age group 20-39
let data2 = new Data(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${data2.sum()} average=${data2.average()}`);
```  

This is way better.  Our program is now made up of a few smaller units, each of which is easy to read and stands on its own.  Having programs split across multiple files also makes things easier when working with `git`, since it means there's less chance that two people will be working on the same line(s) in the same file(s).

After testing that everything still works, we commit to our `refactoring` branch a fourth time:

```sh
$ git add index.js data.js
$ git commit -m "Split file.js into index.js and data.js"
```

### Step 4: Improving Names

There's one last obvious improvement that we can make: our variable names are terrible.  Using names like `data1` and `data2` is often known as a *"bad code smell."*  Something is "off" with this, you can just sense it, even if you aren't sure exactly why.  Names that have to be looked up in order to know what they are don't work (quick: which age group does `data2` store?).

Let's use better names for our data:

```js
// Import our Data class
const { Data } = require('./data');

// age group 0-19
let ageGroupUnder19 = new Data(15, 16, 17);
console.log(`Case data for population age group 0-19: total=${ageGroupUnder19.sum()} average=${ageGroupUnder19.average()}`);

// age group 20-39
let ageGroup20to39 = new Data(56, 2, 67);
console.log(`Case data for population age group 20-39: total=${ageGroup20to39.sum()} average=${ageGroup20to39.average()}`);
```

We can argue about the **best** names to use here, but no matter what we settle on, we've made a big improvement over `data2`.

After testing that everything still works, we commit to our `refactoring` branch a fifth time:

```sh
$ git add index.js
$ git commit -m "Rename age group variables to be more clear"
```

### Step 5: Rebasing and Squashing

Now that we've finished our refactoring, let's get ready to merge this work into `main`.  However, before we do, let's `squash` everything into a single commit.  It took us 5 commits to refactor this code, but in our mind, the end product is really one single thing: we don't care about the steps it took to get here, just the end result.

```
$ git rebase main -i
```

This will start an interactive rebase, opening our editor, and allowing us to specify what to do with each commit:

```
pick 4710009 Extract average() function
pick 0c01069 Extract sum() function, refactor average() to re-use sum()
pick fd8e932 Refactor sum() and average() into a Data class
pick f9d85bf Split file.js into index.js and data.js
pick bfac3d3 Rename age group variables to be more clear

# Rebase ac38daf..bfac3d3 onto ac38daf (2 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified). Use -c <commit> to reword the commit message.
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
```

We want to squash the last 4 commits (`squash`) into the first (`pick`):

```
pick 4710009 Extract average() function
squash 0c01069 Extract sum() function, refactor average() to re-use sum()
squash fd8e932 Refactor sum() and average() into a Data class
squash f9d85bf Split file.js into index.js and data.js
squash bfac3d3 Rename age group variables to be more clear
```

After we save the file, `git` will create a new commit that uses the changes from all 5 commits in a single commit.  The log message will include the combined log messages of all 5 commits.

Try running `git log` to confirm that it worked.

### Step 5: Amending a Commit

Just as we finish our last step, we realize that our commit message wasn't quite right.  We really want to change it before we merge.  To do that, we'll do an **amended commit**, which will change the previous commit instead of making a new one:

```sh
$ git commit --amend
```

This will open your editor again with the previous log message, which we change like so:

```
Refactoring file.js to improve code maintainability:

  * Extract average() function
  * Extract sum() function, refactor average() to re-use sum()
  * Refactor sum() and average() into a Data class
  * Split file.js into index.js and data.js
  * Rename age group variables to be more clear
```

We save and the commit is updated with the new message.  Once again, check that it worked with `git log` and `git show` to see the changes.

NOTE: you can also use `git --amend --no-edit` if you want to update the previous commit to add/change something, but don't want to change the commit message (`--no-edit` means leave the commit message as it is).

### Step 6: Merging our Work

Our `refactoring` branch is finished, and we're ready to merge to `main`:

```
git checkout main
git merge refactoring
git push origin main
```

Our `main` branch should now include the changes from `refactoring` in a single commit.

## Your Turn to Refactor!

Based on the example refactoring walk-through you just read, it's your turn to improve some code.  You are asked to take your SSG repo and refactor it to improve the code's structure, readability, modularity, and maintainability.

Use a similar method to the walk-through above:

1. create a `refactoring` branch off of your latest `main`
1. look through your code to find **at least 3** improvements you could make.  For example:
    1. get rid of global variables
    1. use functions instead of variables to calculate things vs. storing them
    1. separate command-line argument parsing from file parsing from HTML generation from output
    1. improve variable naming
    1. reduce code duplication through shared functions, classes, etc
    1. talk to your friends to see if they have ideas of other improvements you could make
1. each refactoring step should be done in a **separate commit**.  Test your code before you commit changes and don't commit anything that breaks the program.  Use good commit messages to describe what you did
1. each refactoring step can build on the previous one, but don't mix them (e.g., don't solve two separate problems in a single refactoring commit, use two commits instead).
1. when you are done, do an **Interactive Git Rebase** to `squash` all of your refactoring commits into a single commit
1. use an **Amended Git Commit** to update the commit message to make it more clear
1. do a `git merge` on your `main` branch to integrate your `refactoring` branch's changes 
1. do a `git push origin main` to share your changes publicly on GitHub

We will be writing automated tests against this code later, so spend some time refining and improving your code as much as you can.

## Write a Blog Post

Write a blog post about the process of refactoring your code.  What did you focus on in your improvements?  How did you fix your code so it would be better in each step?  How did your interactive rebase go?  Did you find any bugs in your code while you did this?  Did you break your program while changing things?  How did it go using Git to change your project's history?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Single commit on `main` for merged refactoring work |
|---------------|-------------------------|-------------------------------------------------------|
|Example Name   | https://example.com/blog/1 | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca)| 
|Tuan Phong Nguyen| https://blog.andrewnt.dev/post/osd-600-series-rebase | [9c07965](https://github.com/Andrewnt219/paper-csharp/commit/9c07965f64929e9def82f14d1a6ecc9ea41671c4?branch=9c07965f64929e9def82f14d1a6ecc9ea41671c4)| 
|Trang Nguyen| https://tracy016.medium.com/osd600-refactor-and-rebase-208c66b195ca | [8fac32](https://github.com/trangntt-016/static-site-generator/commit/8fac323bc6201edd2c4acff4b4fbf392c7ed5cb3)
|Anatioliy Serputov| https://medium.com/@aserputov/osd-lab-b5f0c62ee13 | [dc62d33](https://github.com/aserputov/qck-ssg-final/commit/dc62d332a20139cd3bf5ee36726f025d48a2bfa2)|
|Minsu Kim| [https://dev.to/mkim219/code-refactoring-3577](https://dev.to/mkim219/code-refactoring-3577) | [970cb1b](https://github.com/mkim219/kimchi-ssg/commit/970cb1b2d41e97b565b0a152a5bc40d38b202ace) | 
| Ahmad Rokay | https://dev.to/ar/refactoring-and-rebasing-lab-5-400k | [0ffa06c5](https://github.com/a-rokay/static-site-generator/commit/0ffa06c506b3fde2d91bbf4029b95f286428c4d5) |
| Gus McCallum | [Blog](https://dev.to/gusmccallum/rebased-and-gitpilled-1k49) | [Commit](https://github.com/gusmccallum/GAS-ssg/commit/1210d7dcec18168daa4b7f76220400ee9dc121ce) |
| Chi Kien Nguyen | https://dev.to/kiennguyenchi/rebase-squash-amend-in-git-20ih | [Commit](https://github.com/kiennguyenchi/potato-generator/commit/a0a986fd2be2c2d11f79dd725d880c4425e9b8a9)
| Thanh Cong Van | https://dev.to/tcvan0707/refactoring-my-code-git-rebase-4lod | [0173054](https://github.com/tcvan0707/txt2html/commit/0173054fb7fe910c4fc6b7c83d42e9cc420f8ee9)| 
| Minh Quan Nguyen | https://dev.to/mqnguyen/refactoring-rebasing-go0 | [f42e5b6](https://github.com/mqnguyen5/mini-ssg/commit/f42e5b673803399803db137ffac99826f6114176) |
| Tuan Thanh Tan | https://dev.to/tuanthanh2067/rewriting-history-in-git-428f | [Commit](https://github.com/tuanthanh2067/cv-ssg/commit/3fcb0c88b5d6149cd46f0c9b0ae1177fd2b5fe0e) |
| Kunwarvir Dhillon | https://dev.to/dhillonks/refactoring-existing-code-and-rebasing-5ae | [b406d2f](https://github.com/dhillonks/cli-ssg/commit/b406d2f2246d1ffeed0eda61e70eba24efa10683) |
| Minh Hang Nguyen | https://dev.to/minhhang107/code-refactoring-and-rebase-1cnp | [2e0b2e9](https://github.com/minhhang107/mh-ssg/commit/2e0b2e9920d5fbc6ad498d16619efff7ed1c194c) |
| Joshua Li | https://dev.to/jli/refactoring-lennah-ssg-141b | [fcb95d9](https://github.com/joshuali7536/LennahSSG/commit/fcb95d90da4c90eb54450112c625def0a21598e8) |
| Xiongye Jiang |https://dev.to/derekjxy/refactoring-with-git-4cn4 | [48515f1](https://github.com/DerekJxy/My-First-SSG/commit/48515f1a2fcd3e21f926df2106406685518842e6) |
| Reza Poursafa | https://medium.com/@rezapscodes/osd600-rebase-squash-and-git-ammend-8b6b09437ea5 | [b84b79b](https://github.com/Reza9472/StaticSiteGenerator/commit/b84b79b7091fe265b7e745ae22ca72e146fb7d39)
| James Mai | https://dev.to/beamazedvariable/week-6-refactoring-and-git-rebase-1ef7 | [6f20f71](https://github.com/BeAmazedVariable/TS-SSG/commit/6f20f71a78dcff2318f039d7b84e10d436e230c9)
| Vivian Vu | https://dev.to/vivianvu/osd600-refactoring-my-ssg-5d7l | [92e007d](https://github.com/hlavu/my-ssg/commit/92e007db2f50f22d3b7407c63e1cee614aa04c4e) |
| Le Minh Pham | [[DPS909] Refactoring My SSG Code](https://medium.com/@lmpham1/dps909-refactoring-my-ssg-code-70344d0e678d) | [Commit](https://github.com/lmpham1/cool_ssg_generator/commit/a9903bf3142b52c49c2b4357b857006b9089791a) |
| Japneet Singh Kalra | [Refactoring](https://dev.to/japneetsingh035/refactoring-the-ssg-convertor-178) | [2271269](https://github.com/japneetsingh035/ModernSSG/commit/2271269d6cd8a0f28e2f474a7155ea3b104fa477)
| Andre Willomitzer | [Code Custodian](https://dev.to/andrewillomitzer/code-custodian-a-lesson-in-refactoring-d9f) | [4dfe023](https://github.com/AndreWillomitzer/textToHTML_V2/commit/4dfe0232d46ea2e270b7bc7b81b6e026d701002d)
| Andrew Tassone | [Refactoring](https://dev.to/drew5494/refactoring-the-great-site-generator-1gl5) | [Commit](https://github.com/drew5494/the-great-site-generator/commit/87ff668cb13ebb6c40451035daadc957de4cf210)
| Luigi Zaccagnini | [Refactoring Code in Octo!](https://dev.to/luigizaccagnini/refactoring-code-in-octo-3397) | [4372ad8](https://github.com/LuigiZaccagnini/octo/commit/4372ad80e6e9687fa8198e765d52cdedbc20192e)
| Eugene Chung | [Refactoring Code cmd-ssg](https://ycechung-opensource.blogspot.com/2021/10/osd600-lab-5-refactoring-cmd-ssg.html) | [6a0e543](https://github.com/ycechungAI/cmd-ssg/commit/6a0e5437068bfb5ede932ccabef6ee0b547ac896)
|Gustavo Tavares  | [Blog Post](https://dev.to/gmotgit/time-to-refactor-1713) | [7cd99f5f](https://github.com/GMOTGIT/GMOT-SSG/commit/7cd99f5f76e27b7f32fe39feb95ca5269870d5cd)| 
| Francesco Menghi | https://dev.to/menghif/refactoring-and-git-rebase-245o | [4a009bb](https://github.com/menghif/dodo-SSG/commit/4a009bbe2cc9693262a2db195c0f73c4c4d2f978)
| Jia Hua Zou | https://medium.com/@jhzou/git-refactor-and-rebase-78e8e5495e19 | [207e0d5](https://github.com/JiaHua-Zou/Jia_SSG/commit/207e0d5a5fe425c17db1b6f8f438a4aeb9b8ce5e) |
| Roxanne Lee | https://medium.com/@Roxanne.Lee/refactoring-and-git-rebase-d3d37c5387dd | [6b5a1b1](https://github.com/rclee91/SiteGen/commit/6b5a1b1) |
| Kevan Yang | https://dev.to/pandanoxes/lab-5-refectory-code-and-git-rebase-359d | [b092da9](https://github.com/Kevan-Y/text-ssg/commit/b092da9bd16a97e51e89fdeba052996b0d10c963) |
| Leyang Yu | https://dev.to/lyu4321/refactor-and-rebase-5ad2 | [fc14895](https://github.com/lyu4321/jellybean/commit/fc14895b8681f445d926fecbf0b531741525b21e) |
 Roman Rezinkin | https://dev.to/romanrezinkin/dps909-lab-5-11hb | [d7fba98](https://github.com/roman-rezinkin/RomanStaticSG/commit/d7fba985840c60241f572285818428db685896a5) |
Suhhee Kim | https://dev.to/suhhee1011/refactoring-the-codes-4hgj | [8690eb4](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/8690eb4132e95d317cc7eae9835f0d21315d8c59) |
Oliver Pham | https://dev.to/oliverpham/how-i-refactored-my-code-ibf | [22003aa](https://github.com/oliver-pham/silkie/commit/22003aa) |
Jun Song | [My Blog](https://dev.to/juuuuuuun/refactoring-13c1) | [10b5254](https://github.com/juuuuuuun/jun-ssg/commit/10b5254e98ca6dbbfd4982dc671ec14487164821) | 
Jiyun Jung | https://dev.to/jjung99/improving-code-through-refactoring-58p9 | [a9a2b5e](https://github.com/jjung99/a1-ssg/commit/a9a2b5e45dd7c61fb55a56b0d1fefa78f8d4666f) | 
Mizuho Okimoto | [Open Source: Rewriting git history(amend/rebase)](https://dev.to/okimotomizuho/open-source-rewriting-git-historyamendrebase-ada) | [9a1ea54](https://github.com/MizuhoOkimoto/pajama-ssg/commit/9a1ea5482d954657f8bcd18408092b7c668cf1c6) | 
Amasia Nalbandian | [Five birds one stone](https://dev.to/amasianalbandian/five-birds-one-stone-294f) | [2a95ec1](https://github.com/AmasiaNalbandian/static-site-generator/commit/2a95ec155678210dc8a83e4fd0136f0bb2c73c8f) | 
Tengzhen Zhao | [My blog](https://dev.to/yodacanada/improving-my-code-through-refactoring-170e) | [f37b03e](https://github.com/Yoda-Canada/Magic-SSG/commit/f37b03e07cad7bc5b6cbf8baeb385b233c0bd506) |
|Antonio Bennett| [Blog](https://dev.to/antoniobennett/refactoring-code-2gf4)|[239c5ed7](https://github.com/Antonio-Bennett/rssg/commit/239c5ed7)|
| Tue Nguyen | [Blog](https://dev.to/tuenguyen2911_67/refactoring-code-5hel) | [949bf80](https://github.com/TueNguyen2911/tue-1st-ssg/commit/949bf805ba76b5b60b024fac6fff7aba5fc5b39d) |
| Andrei Batomunkuev | [Refactoring & Working with Git Rebase](https://medium.com/@andreibatomunkuev/refactoring-working-with-git-rebase-cb3d8a11f637) | [3196947](https://github.com/abatomunkuev/static_site_generator/commit/31969477bd6640935ea8f80eb8989f8ccc98d139) |
| Emily Phan | [ Blog ]( https://dev.to/hphan9/refactoring-code-1aob) | [c25f78](https://github.com/hphan9/shinny-ssg/commit/c25f781614d3e4693473d68a519b36fec9120bdb) |
| Irene Park | [Blog Post](https://dev.to/irenejoeunpark/refactoring-code-from-ssg-23fg) | [63ee4eb](https://github.com/irenejoeunpark/ssgApplication/commit/63ee4eb812eccea0c60590533408e2f1a623a5fd) |
|Qiwen Yu|[Blog](https://dev.to/qiwenyu/refactoring-code-rewriting-git-history-cf2)|[85a4e67](https://github.com/Qiwen-Yu/TextHTMLPress/commit/85a4e67b535b8c8cacf6a08e85fdefd1bb8d2031#diff-5b63cf71490a87d1d0956d82c6eb688a4c95c7b0633c145c2164865eb4c0a8ce)|
|Alex Romanova|https://dev.to/sirinoks/git-rebase-amend-and-refactoring-3m9b |[8d5ff17](https://github.com/sirinoks/SSGNode/commit/9e70243b2094e78a36d86ddd7dc7fee12584fd4e)|
|Diana Belokon | [blog](https://dev.to/belokond/crazy-cleaning-marathon-and-rebasing-torturing-317b) |  [merge](https://github.com/dbelokon/glazed-donut/commit/2c658385ca6005aad439f8475058e66a690ba3e3) |
| Hung Nguyen | [blog](https://dev.to/nguyenhung15913/refactoring-and-rebase-57g7) | [merge](https://github.com/nguyenhung15913/OSD600-SSG/commit/e27246018b2bf325c25f5a63fdae1994f8e0990b#diff-51a1f05af85e342e3c849b47d387086476282d5f50dc240c19216d6edfb1eb5a) |
| Duc Bui Manh | [blog](https://medium.com/@manhducdkcb/code-refactoring-d6cb3e5b97d4) |  [c0cb195](https://github.com/DukeManh/OSD_SSG/commit/c0cb195868f08da22257fe9ed1544f7de9921b5a) |