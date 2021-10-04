# Lab 3

## Due Date

Friday Oct 1 by Midnight.

## Overview

This week we are going to practice using git to manage multiple simultaneous changes in a single project, and use git merges.  To do this we'll continue to add some features to our SSG repos. This lab will help you practice the following:

- creating multiple branches to work on new features and fix bugs
- working on multiple code changes in parallel on separate topic branches
- adding features to existing code
- using `git merge` to do `fast-forward` and `three-way-recursive` merges
- fixing merge conflicts
- how to find and identify commits on GitHub

## Step 1. Pick your Features

You are going to make changes to your repo (i.e., you can work on your own code this week).  Pick 2 of the following features to add to your project:

1. Add an optional `-l`, `--lang`, and/or `\l` flag, which indicates the language to use when generating the [lang](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang) attribute on the root `<html>` element.  For example, `--lang fr` would mean that the HTML documents are in French, and would include `<html lang="fr">`, while `-l pt-BR` would mean the text is using Brazilian Portuguese: `<html lang="pt-BR">`.  By default, use `en-CA` for Canadian English.
1. Make sure that the program exits with appropriate error codes in all cases.  If there are no errors, exit with `0`.  Otherwise, exit with a non-zero exit code (e.g., `-1`).
1. Add support for inline `<code>` blocks.  In Markdown, enclosing text in a single backtick causes the text to HTML to get rendered as `<code>...text...</code>`.
1. Add support for a [horizontal rule](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/hr) in Markdown.  The Markdown `---` should get converted to an `<hr>` tag.

In your project's GitHub repo, file Issues for each of the features you want to add, and discuss the changes you will make in the Issue's descriptions.  Make sure the Issues are complete and detailed.

## Step 2. Create Topic Branches

For each of your chosen features, create a new topic branch.  For example, if you filed Issue #10 and Issue #11 you need to create 2 new topic branches off of `master` (or `main`, depending on what your default branch is):

```sh
# change master to main if that's your default branch
$ git checkout master
$ git checkout -b issue-10
$ git checkout -b issue-11
```

All work for Issue #10 should happen on the `issue-10` branch.  All work for Issue #11 should happen on the `issue-11 branch`.  None of your work should happen on `master`!  All work should be done on one of the **topic branches** you just made.

NOTE: you switch between your branches using `git checkout issue-10` or `git checkout issue-11` (use your branch names).  You can only switch branches if your working directory is **clean** (i.e., you committed any changes).

## Step 3. Implement Your Features

Throughout the week work on your two features.  You are free to discuss strategies and ideas with your classmates, but you must do your own work in the respective branches you created above (no pull requests this time, sorry!).

Your two features will likely involve modifying the same files and/or functions.  This is fine and to be expected.  Resist the desire to share any code between branches!  Keep all work for each feature in its own topic branch, and touch as little code as possible in each branch.  The less code you change, the easier it will be to merge everything later.

You can work on the features one after the other, or in parallel.  With software, it's common and often helpful to do more than one thing at a time: if you get stuck on one, you can switch to the other.

One of git's powers is to allow you to have many different versions of the same code all in existence at the same time.  This lets you quickly move back and forth between different projects on the same repository, without having to worry about losing your work.

Remember to `git add` and `git commit` as you go, and put all your commits on the correct branch.  Every change for Issue #10 goes on the issue-10 branch, etc.

## Step 4. Merge You First Feature Branch

When you have completed both features, and each branch contains the necessary code, it's time to **merge**.

We merge **into** a branch, so start by switching to your default branch (i.e., `master` or `main`) and merge the first feature branch (e.g., issue-10):

```sh
# change master to main if that's your default branch
$ git checkout master
$ git merge issue-10
```

This merge should go smoothly, and assuming you haven't changed anything on `master` since you created your topic branches, git will do a `fast-forward` merge.  Confirm that it did, using `git log`.  If it didn't, determine why not.

## Step 5. Merge You Second Feature Branch

After you've merged your first branch, it's time to merge the second (e.g., `issue-11`):

```sh
# change master to main if that's your default branch
$ git checkout master
$ git merge issue-11
```

This merge will likely require a `three-way recursive` merge, since git can't `fast-forward` your `master` branch.  You may also need to deal with merge conflicts.

Make sure you fix any/all merge conflicts before you complete the merge.  If you need help, ask on Slack.

When you're done, the `master` branch should contain the code for both feature branches, and both features should be working. Make sure your merges didn't break anything! 

Test, test, test, and test again.  Is the `master` branch still working?  Do you need to fix anything before going to the next step?  If so, commit to `master` to correct the problem(s).  Keep track of this, and discuss in your blog below.

## Step 6. Push your Master Branch to GitHub

Push your fully merged and tested `master` branch to GitHub:

```sh
# change master to main if that's your default branch
$ git push origin master
```

## Step 7. Close your Issues

Close your original issues, and provide a link in the comments to the merge commit on GitHub that closes the feature.  On GitHub the URL for a commit follows this format:

https://github.com/username/project-name/commit/commit-sha

For example, the `11a9e21d73df8cbd67db7163b42b30e052fbcca0` commit (which we can shorten to `11a9e21`) for this repo is at:

https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

When you close your issue, add a comment like this:

> Closed by https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

## Step 8. Write a Blog Post

Write a blog post about the process of working in parallel branches in your project.  In your post, include links to everything you discuss (e.g., the project repo, your issues, your merge commits).

Discuss what you did, the changes you made for your features, and the process of doing your merges.  What problems did you have?  What did you learn?  What would you do differently next time?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issues URLs | Merge Commit URLs |
|---------------|-------------------------|---------------|-------------------------------|
|Example Name   | https://example.com/blog/1 | [10](https://github.com/example/tool-name/issues/10), [11](https://github.com/example/tool-name/issues/11) | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca), [10b146ff](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/10b146ff54a196bfbd120322d0a7fa56b8070892) |
| Tuan Phong Nguyen | https://blog.andrewnt.dev/post/osd-600-series-merge-conflict | [`lang` flag](https://github.com/Andrewnt219/paper-csharp/issues/1), [hr markdown](https://github.com/Andrewnt219/paper-csharp/issues/2) | [`lang` flag](https://github.com/Andrewnt219/paper-csharp/commit/b76556c2bf71f77dcab372e01c46ddcc0880ac5b), [hr markdown](https://github.com/Andrewnt219/paper-csharp/commit/f577b4a4915e202c2d5204c070563e77ff183b8d)
|Minsu Kim| https://dev.to/mkim219/branching-and-merging-5cm6 | [#14](https://github.com/mkim219/kimchi-ssg/issues/14), [#15](https://github.com/mkim219/kimchi-ssg/issues/15) | [bba15fe](https://github.com/mkim219/kimchi-ssg/commit/bba15fe9d5e16a9202e4f13634d004cde11bd712), [49c160e](https://github.com/mkim219/kimchi-ssg/commit/49c160e288a7e1fb2e6bf438c307b7ea6955e6a3)  |
| Ahmad Rokay | https://dev.to/ar/branches-and-merging-lab-3-5hg4 | [7](https://github.com/a-rokay/static-site-generator/issues/7), [8](https://github.com/a-rokay/static-site-generator/issues/8) | [f4db2cc](https://github.com/a-rokay/static-site-generator/commit/f4db2cc4a16797e56011183d9c16e4e11ee713d1#diff-7bf7bc40cb9ca748e62749e6c457348ea229b3f428723df76ee99bbd467e3a8f), [ae1db7d](https://github.com/a-rokay/static-site-generator/commit/ae1db7d58abde21b23f419a739043d538a236f98#diff-7bf7bc40cb9ca748e62749e6c457348ea229b3f428723df76ee99bbd467e3a8f) |
| Japneet Kalra | https://dev.to/japneetsingh035/adding-features-to-existing-code-merging-the-branches-31ji | [Add an optional -l, --lang feature](https://github.com/japneetsingh035/ModernSSG/issues/15),[Add support for a horizontal rule in Markdown](https://github.com/japneetsingh035/ModernSSG/issues/17),[Add support for inline blocks in generated Html pages](https://github.com/japneetsingh035/ModernSSG/issues/16) | [d7244e14](https://github.com/japneetsingh035/ModernSSG/commit/d7244e141be720e83c6d7fbb418fa38dcecae22c#diff-4ac05fd3ba0c39c88de3ae3c64864f8f215d1563fdf0af906d715e0a45360c97),[e59061b](https://github.com/japneetsingh035/ModernSSG/commit/e59061b15158983b56827e086e573fe3f2a7c5c3#diff-4ac05fd3ba0c39c88de3ae3c64864f8f215d1563fdf0af906d715e0a45360c97) |
| Jia Hua Zou | https://medium.com/@jhzou/merging-64cd1f10def7 | [#15](https://github.com/JiaHua-Zou/Jia_SSG/issues/15) , [#16](https://github.com/JiaHua-Zou/Jia_SSG/issues/16) | [#15](https://github.com/JiaHua-Zou/Jia_SSG/commit/8b16518439083e58f87e2f5f4f143a8637ab8b3a) , [Part of #15](https://github.com/JiaHua-Zou/Jia_SSG/commit/0db818bf26b162613f9a16f798b6944117e1f7de) , [#16](https://github.com/JiaHua-Zou/Jia_SSG/commit/dbad0e935290d7da73616312cd08122150d286a3) |
| Roman Rezinkin | https://dev.to/romanrezinkin/lab-3-open-source-45bd | [#19](https://github.com/roman-rezinkin/RomanStaticSG/issues/19), [#21](https://github.com/roman-rezinkin/RomanStaticSG/issues/21) | [Issue#19(dcae6b4)](https://github.com/roman-rezinkin/RomanStaticSG/commit/dcae6b470f4c9a012f6c29c1198a7da992eb93a0), [Issue#21(662b1c9)](https://github.com/roman-rezinkin/RomanStaticSG/commit/662b1c98b0e3afa5b2f006d6fea12013af7a9593) |
| Francesco Menghi | https://dev.to/menghif/dealing-with-merge-conflicts-26nj | [13](https://github.com/menghif/dodo-SSG/issues/13), [14](https://github.com/menghif/dodo-SSG/issues/14) | [bf1615c](https://github.com/menghif/dodo-SSG/commit/bf1615cbc3cb73b1bfcc12328654383adeb27a3d), [1b95d5f](https://github.com/menghif/dodo-SSG/commit/1b95d5fe43e9a3baf85d308c8888c3e7ed35727f) |
| Trang Nguyen | https://tracy016.medium.com/osd600-working-with-git-merge-and-git-branch-f8cdc9567bfd | [5](https://github.com/trangntt-016/static-site-generator/issues/5), [6](https://github.com/trangntt-016/static-site-generator/issues/6) | [6df3a](https://github.com/trangntt-016/static-site-generator/commit/6df3a5c436eaa6ed1e25ac5c93d3c3966942b136),[99f6](https://github.com/trangntt-016/static-site-generator/commit/99f67441069af8b9906993886522929b686211d9)
| Thanh Cong Van | https://dev.to/tcvan0707/working-with-branch-and-merge-2kfk | [Issue #9](https://github.com/tcvan0707/txt2html/issues/9), [Issue #10](https://github.com/tcvan0707/txt2html/issues/10) | [38691bb](https://github.com/tcvan0707/txt2html/commit/38691bbb06b93234433cd587414245600c663f37),[5319fb](https://github.com/tcvan0707/txt2html/commit/5319fb423a31733039cdc7377a92ea912fd48f47) 
| Kunwarvir Dhillon | https://dev.to/dhillonks/addressing-merge-conflicts-4h99 | [#13](https://github.com/dhillonks/cli-ssg/issues/13), [#15](https://github.com/dhillonks/cli-ssg/issues/15) | [89ea750](https://github.com/dhillonks/cli-ssg/commit/89ea75099fc44a7095cb3d6cb77179e07940babb), [0e1d4c8](https://github.com/dhillonks/cli-ssg/commit/0e1d4c8c578f5b337e519b3ed14160b5eee5cc9c)
| Joshua Li | https://dev.to/jli/parallel-updates-21c0 | [Issue #13 - Inline Code](https://github.com/joshuali7536/LennahSSG/issues/13), [Issue #14 - \<hr>](https://github.com/joshuali7536/LennahSSG/issues/14) | [Merge for both](https://github.com/joshuali7536/LennahSSG/commit/ca45d34), [inline code parent](https://github.com/joshuali7536/LennahSSG/commit/ce8f1dbbe1a5ee9ff824447f252d2b05fcddbd76), [\<hr> parent](https://github.com/joshuali7536/LennahSSG/commit/5d4b2a5d9d50fcd49e5d7800fcaa6f0b4f43ccb5)
| Tuan Thanh Tan | https://dev.to/tuanthanh2067/working-with-parallel-branches-in-git-5jd | [Issue #18](https://github.com/tuanthanh2067/cv-ssg/issues/18), [Issue #19](https://github.com/tuanthanh2067/cv-ssg/issues/19) | [77d8015](https://github.com/tuanthanh2067/cv-ssg/commit/77d8015a6bf6ff1529daf1b004e130b9111980df),[fd58db1](https://github.com/tuanthanh2067/cv-ssg/commit/fd58db14022d83776f31b4ee84c712d5236c1205) 
| Minh Hang Nguyen | https://dev.to/minhhang107/merges-and-conflicts-2de0 | [#8](https://github.com/minhhang107/mh-ssg/issues/8), [#9](https://github.com/minhhang107/mh-ssg/issues/9) | [bca2d96](https://github.com/minhhang107/mh-ssg/commit/bca2d96119c251e6d18894c2f460f51dc1719b65), [813e9f8](https://github.com/minhhang107/mh-ssg/commit/813e9f844b937ec78235930172cea493f5acb7dc) 
| Chi Kien Nguyen | https://dev.to/kiennguyenchi/osd600-week-4-lab-3-2iha | [Lang](https://github.com/kiennguyenchi/potato-generator/issues/8), [Hr](https://github.com/kiennguyenchi/potato-generator/issues/9) | [Lang](https://github.com/kiennguyenchi/potato-generator/commit/519c1ae483b47095bec68f6d0fb8ea217b850a5b), [Hr](https://github.com/kiennguyenchi/potato-generator/commit/4985b431c2e8f4ea2069c22eaef75da51ee8eccc)
| Andrew Tassone | https://dev.to/drew5494/adding-language-support-and-more-the-great-site-generator-1jkl | [Lang](https://github.com/drew5494/the-great-site-generator/issues/12), [Error handling](https://github.com/drew5494/the-great-site-generator/issues/13) | [Lang](https://github.com/drew5494/the-great-site-generator/commit/2c310435604f12cfaa453ed345d2596249751957), [Error Handling](https://github.com/drew5494/the-great-site-generator/commit/f5bcbe3880b5f6b307e22ec60c8da715564a3cba)
|Gus McCallum | [Blog](https://dev.to/gusmccallum/i-m-mergin-here-4n9h) | [Issue 1](https://github.com/gusmccallum/GAS-ssg/issues/17) [Issue 2](https://github.com/gusmccallum/GAS-ssg/issues/18) | [Merge Commit 1](https://github.com/gusmccallum/GAS-ssg/commit/36925e8b21f48e02696b0bfd5e4728c7943e454f) [Merge Commit 2](https://github.com/gusmccallum/GAS-ssg/commit/b83b76851e61379f185db46a580dcd6f5a3f8519) |
|Antonio Bennett| [Dev Blog](https://dev.to/antoniobennett/adding-new-features-to-rssg-and-git-merging-branches-4dl1)|[12](https://github.com/Antonio-Bennett/rssg/issues/12), [13](https://github.com/Antonio-Bennett/rssg/issues/13)|[b52938a](https://github.com/Antonio-Bennett/rssg/commit/b52938a7), [8b70bf0](https://github.com/Antonio-Bennett/rssg/commit/8b70bf0f)|
| Minh Quan Nguyen | https://dev.to/mqnguyen/branches-and-merges-1me5 | [10](https://github.com/mqnguyen5/mini-ssg/issues/10), [11](https://github.com/mqnguyen5/mini-ssg/issues/11) | [17156c7](https://github.com/mqnguyen5/mini-ssg/commit/17156c7ecd3b8eb20717a902a1802e2e771d56b2), [70f498b](https://github.com/mqnguyen5/mini-ssg/commit/70f498bda3d6092dbb1ca09098e7991e83d545e7) |
| Anatoliy Serputov | https://medium.com/@aserputov/lab-3-osd-e9adc8d63b01| [7](https://github.com/aserputov/qck-ssg-final/issues/7), [8](https://github.com/aserputov/qck-ssg-final/issues/8) | [8591897](https://github.com/aserputov/qck-ssg-final/commit/85918973c319fe89c39f5d149a210a87d69591d8), [5d999ce](https://github.com/aserputov/qck-ssg-final/commit/5d999ce255f6019d6a9454b8d57f4d939dda1206) |
| Le Minh Pham | https://medium.com/@lmpham1/dps909-new-features-dealing-with-merge-conflicts-e2da89cdc887 | [lang option](https://github.com/lmpham1/cool_ssg_generator/issues/12), [horizontal rule markdown](https://github.com/lmpham1/cool_ssg_generator/issues/13) | [`lang` commit](https://github.com/lmpham1/cool_ssg_generator/commit/4d177e07c163b83a9a142ff32cd86953b9a9a2b5), [`<hr/>` commit](https://github.com/lmpham1/cool_ssg_generator/commit/f8d1af255ddf2ce56e357ca8e353c3594bd7bcfc) |
| Vivian Vu | https://dev.to/vivianvu/osd600-working-in-multiple-branches-g7d| [19](https://github.com/hlavu/my-ssg/issues/19), [20](https://github.com/hlavu/my-ssg/issues/20) | [8a6bbe](https://github.com/hlavu/my-ssg/commit/8a6bbe), [159b3d](https://github.com/hlavu/my-ssg/commit/159b3d) |
| Jun Song | [My Blog (੭•̀ᴗ•̀)੭](https://dev.to/juuuuuuun/about-merge-and-commit-5h7m) | [12](https://github.com/juuuuuuun/jun-ssg/issues/12), [13](https://github.com/juuuuuuun/jun-ssg/issues/13) | [```<code>``` feature](https://github.com/juuuuuuun/jun-ssg/commit/b9526d6), [```<hr/>``` feature](https://github.com/juuuuuuun/jun-ssg/commit/95dabd4) |
| Eugene Chung | https://ycechung-opensource.blogspot.com/2021/10/lab-3-merge-conflict-and-resolution.html | [28](https://github.com/ycechungAI/cmd-ssg/issues/28), [29](https://github.com/ycechungAI/cmd-ssg/issues/29) | [```<error msg>``` feature](https://github.com/ycechungAI/cmd-ssg/commit/090ed1d), [```<hr>``` feature](https://github.com/ycechungAI/cmd-ssg/commit/9129099) |
| Roxanne Lee | https://medium.com/@Roxanne.Lee/git-merges-607e5fc7aa8a | [11](https://github.com/rclee91/SiteGen/issues/11), [12](https://github.com/rclee91/SiteGen/issues/12) | [5654ed5](https://github.com/rclee91/SiteGen/commit/5654ed5), [e552ada](https://github.com/rclee91/SiteGen/commit/e552ada) |
| Kevan Yang | https://dev.to/pandanoxes/lab-3-merging-and-resolving-code-conflict-3304 | [19](https://github.com/Kevan-Y/text-ssg/issues/19), [20](https://github.com/Kevan-Y/text-ssg/issues/20) | [f2608c4](https://github.com/Kevan-Y/text-ssg/commit/f2608c40fddb515cbea415c6cc9b99dc406cf21f), [bc7ec05](https://github.com/Kevan-Y/text-ssg/commit/bc7ec057a318cd921d366813c4f34baff2d0657b) |
| Andre Willomitzer | https://dev.to/andrewillomitzer/my-repo-has-branches-and-their-branches-have-branches-4a18 | [--lang issue](https://github.com/AndreWillomitzer/textToHTML_V2/issues/12), [exitCode issue](https://github.com/AndreWillomitzer/textToHTML_V2/issues/13), [error handling](https://github.com/AndreWillomitzer/textToHTML_V2/issues/4) | [--Lang Commit](https://github.com/AndreWillomitzer/textToHTML_V2/commit/a29de75d9b266bfc4af5ba8915d1cef493e01c28), [exitCode/error commit](https://github.com/AndreWillomitzer/textToHTML_V2/commit/5537676dcd2c77972ce1e901242dcf0b12819a6c) |
| Tue Nguyen | https://dev.to/tuenguyen2911_67/merging-branches-3hi7 | [Issue 17](https://github.com/TueNguyen2911/tue-1st-ssg/issues/17), [Issue 16](https://github.com/TueNguyen2911/tue-1st-ssg/issues/16), [Issue 14](https://github.com/TueNguyen2911/tue-1st-ssg/issues/14) | [f3b10b6](f3b10b6d4c58a92dfca86f08140fa240ada78246), [92040d0](https://github.com/TueNguyen2911/tue-1st-ssg/commit/92040d0f07ff307d0f3cd2ca79dc294e6e71d5aa) |
| Oliver Pham | https://dev.to/oliverpham/first-issue-with-parallel-branches-5hg8 | [14](https://github.com/oliver-pham/silkie/issues/14), [15](https://github.com/oliver-pham/silkie/issues/15) | [39394a1](https://github.com/oliver-pham/silkie/commit/39394a1), [164bd60](https://github.com/oliver-pham/silkie/commit/164bd60) |
| Reza Poursafa | https://medium.com/@rezapscodes/osd600-git-merges-and-simultaneous-changes-bd1660ced28c | [#16](https://github.com/Reza9472/StaticSiteGenerator/issues/16) , [#17](https://github.com/Reza9472/StaticSiteGenerator/issues/17) | [7539794](https://github.com/Reza9472/StaticSiteGenerator/pull/18/commits/75397942dcdd87db7e8fccba72b0f3e5b321b823) , [d0879f8](https://github.com/Reza9472/StaticSiteGenerator/pull/19/commits/d0879f8ff2400804fce0c0d1f0c6bd83ba664d9e)
| Hung Nguyen | https://dev.to/nguyenhung15913/learning-to-merge-different-branches-4c3o | [#11](https://github.com/nguyenhung15913/OSD600-SSG/issues/12) [#12](https://github.com/nguyenhung15913/OSD600-SSG/issues/13) | [c9f72f1](https://github.com/nguyenhung15913/OSD600-SSG/commit/c9f72f123133250897eef3e27a0f5c0df3e3145d#diff-e8ba56b7852a747928456dd8ad6bc1c92a747d806b5feb04e59563044567484c) [72efea5](https://github.com/nguyenhung15913/OSD600-SSG/commit/72efea5358c4b1423e1b7394d286b225930dc785#diff-e8ba56b7852a747928456dd8ad6bc1c92a747d806b5feb04e59563044567484c) |
| Alex Romanova | https://dev.to/sirinoks/merging-isn-t-bad-13d9 | [lang](https://github.com/sirinoks/SSGNode/issues/22), [exits](https://github.com/sirinoks/SSGNode/issues/23), [hr](https://github.com/sirinoks/SSGNode/issues/24) | [c1e5c4f](https://github.com/sirinoks/SSGNode/pull/25/commits/c1e5c4f1260c2bcab1825f2c6076c0b5742623c5), [41a214c](https://github.com/sirinoks/SSGNode/pull/26/commits/41a214cbafed94770cb480c3e6cea49033b4c602), [3317d95](https://github.com/sirinoks/SSGNode/pull/27/commits/3317d95fcb453b7b130015e67800f1f8c9b9bc6c) |
| Irene Park | https://dev.to/irenejoeunpark/adding-new-feature-of-markdown-in-my-ssg-application-36k4 | [#14](https://github.com/irenejoeunpark/ssgApplication/pull/16) [#15](https://github.com/irenejoeunpark/ssgApplication/pull/17) |  [a601620](https://github.com/irenejoeunpark/ssgApplication/commit/c47a2499f6ee3d4c243548ecf1b0d8583e1c937b),[c47a249](https://github.com/irenejoeunpark/ssgApplication/commit/a60162093a10155a9433038a277929d75f5d0f16) |
|Gustavo Tavares  | [Blog Post](https://dev.to/gmotgit/i-can-merge-actually-git-did-it-for-me-p87) | [12](https://github.com/GMOTGIT/GMOT-SSG/issues/12), [13](https://github.com/GMOTGIT/GMOT-SSG/issues/13) | [250fad9b](https://github.com/GMOTGIT/GMOT-SSG/commit/250fad9bebf848bcf848ca2dd170efc9ce114813), [f9776a41](https://github.com/GMOTGIT/GMOT-SSG/commit/f9776a41d6dbea0f0c6b34b9415ab3cf870e0687) |
| Leyang Yu | https://dev.to/lyu4321/adding-features-branches-and-merges-6a8 | [12](https://github.com/lyu4321/jellybean/issues/12), [13](https://github.com/lyu4321/jellybean/issues/13), [14](https://github.com/lyu4321/jellybean/issues/14) | 12: [d182600](https://github.com/lyu4321/jellybean/commit/d1826009df7e3b1d314f7074fe6d7f64027d0d37), 13: [cf3c65d](https://github.com/lyu4321/jellybean/commit/cf3c65d17787ff6c5545b94e485ac3cc2b5c641d), [37f645a](https://github.com/lyu4321/jellybean/commit/37f645a4bcddff711b188ea945356fd7e6f36809), 14: [de86ee8](https://github.com/lyu4321/jellybean/commit/de86ee8eda66b547f4ab4d31d07929a7124e9d6b), [aef94ca](https://github.com/lyu4321/jellybean/commit/aef94cabc7071e45eb3850b3d467a88c351197d6), Conflict: [ae3718e](https://github.com/lyu4321/jellybean/commit/ae3718e2453ba6273e9eb09bb461f579530af408), [0c9f7c1](https://github.com/lyu4321/jellybean/commit/0c9f7c1a697ab18a8138aca7dbe8971ba695b72b) |
| Xiongye Jiang | https://dev.to/derekjxy/merges-on-github-aod | [#24](https://github.com/DerekJxy/My-First-SSG/issues/24),  [#25](https://github.com/DerekJxy/My-First-SSG/issues/25) | [c7aecf4](https://github.com/DerekJxy/My-First-SSG/commit/c7aecf480827caa3d0e8bdd421d22c4bbe3947b5), [b8882f6](https://github.com/DerekJxy/My-First-SSG/commit/b8882f64e10a8cf201a86a1ed023f03971720817) |
| Amasia Nalbandian | [Diversion](https://dev.to/amasianalbandian/diversion-e8g) | [18](https://github.com/AmasiaNalbandian/static-site-generator/issues/18), [19](https://github.com/AmasiaNalbandian/static-site-generator/issues/19) | [d387ecc](https://github.com/AmasiaNalbandian/static-site-generator/commit/d387eccb4566c2b9bf5c004e76547c10e62808a5), [02b322f](https://github.com/AmasiaNalbandian/static-site-generator/commit/02b322f4b2d236505ab82e9ace190ead85b55e6b) |
James Mai | https://dev.to/beamazedvariable/week-4-the-really-helped-out-4p9m | [10](https://github.com/BeAmazedVariable/TS-SSG/issues/10) [11](https://github.com/BeAmazedVariable/TS-SSG/issues/11)| [fdb4d9 for issue-11](https://github.com/BeAmazedVariable/TS-SSG/commit/fdb4b9de48ca2fcd0c309f18f33ecc341cf362a1) and 2a782 for issue-10 |
Diana Belokon | https://dev.to/belokond/working-on-different-branches-in-parallel-2oa4 | [Issue#10](https://github.com/dbelokon/glazed-donut/issues/10) and [Issue#9](https://github.com/dbelokon/glazed-donut/issues/9) | [81fca65758f777d58b4a191c5e7649b323f3422d](https://github.com/dbelokon/glazed-donut/commit/81fca65758f777d58b4a191c5e7649b323f3422d), [54261f0a299a126a2324a8251d231da5870ce51b](https://github.com/dbelokon/glazed-donut/commit/54261f0a299a126a2324a8251d231da5870ce51b)
| Mizuho Okimoto | https://dev.to/okimotomizuho/open-source-multiple-branches-and-git-merges-2f69 | [17](https://github.com/MizuhoOkimoto/pajama-ssg/issues/17), [18](https://github.com/MizuhoOkimoto/pajama-ssg/issues/18) | [45e4957](https://github.com/MizuhoOkimoto/pajama-ssg/commit/45e4957), [9f8b2dc](https://github.com/MizuhoOkimoto/pajama-ssg/commit/9f8b2dc) |
Luigi Zaccagnini | https://dev.to/luigizaccagnini/merging-branches-with-git-199e | [Issue#10](https://github.com/LuigiZaccagnini/octo/issues/10), [Issue#9](https://github.com/LuigiZaccagnini/octo/issues/9) | [a36bcf8](https://github.com/LuigiZaccagnini/octo/commit/a36bcf87ad6341aece8569157276a87e4cf68ec9), [acbfa90](https://github.com/LuigiZaccagnini/octo/commit/acbfa904cb9536d0be98937a626e0f9de29bb461) |
Tengzhen Zhao | https://dev.to/yodacanada/lab3-fast-forward-merge-and-three-way-recursive-merge-3bog | [issue#9](https://github.com/Yoda-Canada/Magic-SSG/issues/9), [issue#10](https://github.com/Yoda-Canada/Magic-SSG/issues/10) | [02598ce](https://github.com/Yoda-Canada/Magic-SSG/commit/02598cea1db16aa5e25298b943c923df7ce976a0), [cc8099d](https://github.com/Yoda-Canada/Magic-SSG/commit/cc8099d9bb84df685bbe926661e0c70bbf5b72f3) |
| Andrei Batomunkuev | https://medium.com/@andreibatomunkuev/working-with-merge-c4d56203bec6 | [issue#10](https://github.com/abatomunkuev/static_site_generator/issues/10), [issue#11](https://github.com/abatomunkuev/static_site_generator/issues/11), [three-way-recursive merge](https://github.com/abatomunkuev/static_site_generator/issues/12) |  [e257533](https://github.com/abatomunkuev/static_site_generator/commit/e257533f2b703ebe377ed591810cd29738c605f8), [ec74aad](https://github.com/abatomunkuev/static_site_generator/commit/ec74aade6dd043daf8ad1b7648fda691d4da77ae), [three-way-recursive merge commmit](https://github.com/abatomunkuev/static_site_generator/commit/217c612907e4202ffb743eeb72adbbc2a8e5c050)
Ritik Bheda | https://dev.to/ritikbheda/resolving-merge-conflicts-4fh4 | [Issue#10](https://github.com/ritikbheda/commandline-ssg/issues/10) and [Issue#11](https://github.com/ritikbheda/commandline-ssg/issues/11) | [bea4f](https://github.com/ritikbheda/commandline-ssg/commit/bea4fd1c556845d481f0b58d19411f5dbf279310), [d18022](https://github.com/ritikbheda/commandline-ssg/commit/d1802228477c07d4a3a71a7eebae534f9e53660a), [25331](https://github.com/ritikbheda/commandline-ssg/commit/25331ade49210952568a219fb110d5d988fd5da3)
|SUHHEE KIM|https://dev.to/suhhee1011/merging-to-main-branch-and-working-on-different-branches-2575|[Issue#21](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/issues/21) [Issue#22](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/issues/22)| [8b09ad1](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/8b09ad1fb443d3165e273ff7925971dc521a81f9),[5a735a5](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/5a735a585c0e48ff1f0425cc9a9c026de9ce5441)| 
| Emily Phan | https://dev.to/hphan9/git-merge-and-git-branch-4c4l | [Issue#13](https://github.com/hphan9/shinny-ssg/issues/13) , [Issue#14](https://github.com/hphan9/shinny-ssg/issues/14) | [three-way-recursive-merge](https://github.com/hphan9/shinny-ssg/commit/7ee965281712788a23eee40272aeabeeb6d32fb2) [lang](https://github.com/hphan9/shinny-ssg/commit/f9943a56029bf17db3f28154cbe7dc7fb8ccbe8a) |
| Duc Bui Manh | https://medium.com/@manhducdkcb/understanding-git-branching-strategy-b9393a605258 | [#10](https://github.com/DukeManh/OSD_SSG/issues/10) , [#11](https://github.com/DukeManh/OSD_SSG/issues/11) | [08a2e76](https://github.com/DukeManh/OSD_SSG/commit/08a2e76872712548d714cefc1555e6b0e67fd523), [4d3cf6a](https://github.com/DukeManh/OSD_SSG/commit/2b93a8bd3b412eb1d496858173a85d081df9845a), [3-way](https://github.com/DukeManh/OSD_SSG/commit/7e5b0c4aa02864d0764b28c80c77dfe4646b1c27)
| Gerardo Enrique Arriaga Rendon | [Parallel development and solving timeline conflicts](https://dev.to/jerryhue/parallel-development-and-solving-timeline-conflicts-16lp) | [Accept option to change the output folder name](https://github.com/JerryHue/yassgy/issues/8), [Implement language tags to mark the HTML document](https://github.com/JerryHue/yassgy/issues/9) | [fd6255c](https://github.com/JerryHue/yassgy/commit/fd6255c9bba26f3bfe3c3a9b28ae7e7a4a8a6f86), [f303e21](https://github.com/JerryHue/yassgy/commit/f303e21b55c68a633e455ee14b5028591dd17086), [three-way commit](https://github.com/JerryHue/yassgy/commit/f111bb1ae1cfbbd7dfc16307804d70205cbd911d) |
| Qiwen Yu | https://dev.to/qiwenyu/lab3-5b4n | [issue-06](https://github.com/Qiwen-Yu/TextHTMLPress/issues/6), [issue-07](https://github.com/Qiwen-Yu/TextHTMLPress/issues/7) | [three-way recursive merge](https://github.com/Qiwen-Yu/TextHTMLPress/commit/9285d292a0fa6468f8916d2e9b0bb39ca6656b44), [fix issue 06](https://github.com/Qiwen-Yu/TextHTMLPress/commit/9d855d4886ddde10658a377b92b2ccde4efd74dc) |
| Jiyun Jung | https://dev.to/jjung99/adding-new-features-401f | [issue-08](https://github.com/jjung99/a1-ssg/issues/8), [issue-09](https://github.com/jjung99/a1-ssg/issues/9) | [7cb9ce449f90f3a3eb1c5151ab159a3219eda6af](https://github.com/jjung99/a1-ssg/commit/7cb9ce449f90f3a3eb1c5151ab159a3219eda6af), [9bf25a53f498df6e29c2993fe359807ba217849c](https://github.com/jjung99/a1-ssg/commit/9bf25a53f498df6e29c2993fe359807ba217849c) |