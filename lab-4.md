# Lab 4

## Due Date

Friday Oct 8th by Midnight.

## Overview

This week we are going to practice using git remotes and merges to collaborate with our peers on some code changes.

To accomplish this we'll continue to add a new feature to our SSG repos. This lab will help you practice the following:

- creating branches to work on new features and fix bugs
- working on a more complex code change in another project you didn't write
- using `git remote` and sharing commits, branches
- using tracking branches
- understanding the difference between `git push`, `git pull`, and `git fetch`
- working with Draft Pull Requests on GitHub
- reviewing and testing a branch from another repo locally
- using `git merge`
- using `git push` to update a remote repo
- manually closing pull requests by merging/pushing

**NOTE:** it is *highly* recommended that you watch this week's video on git remotes before you start this lab. We're going to use a number of features of git that are important to understand going forward, so please ask questions if you get stuck.

## New SSG Feature: Support --config with Config File

### Description

Users want to be able to specify all of their SSG options in a JSON formatted configuration file instead of having to pass them all as command line arguments every time.  For example, consider the following config file, `./ssg-config.json`:

```json
{
  "input": "./site",
  "output": "./build",
  "stylesheet": "https://cdn.jsdelivr.net/npm/water.css@2/out/water.css",
  "lang": "fr"
}
```

A user could run the SSG by doing either of the following:

```bash
# Option 1: use command line arguments:
ssg --input ./site --output ./build --stylesheet https://cdn.jsdelivr.net/npm/water.css@2/out/water.css --lang fr

# Option 2: use a config file
ssg --config ./ssg-config.json
```

The config file option means we can have a much shorter command, and instead store our options in a file.

### Requirements

1. The `-c` or `--config` flags accept a file path to a JSON config file.
1. If the file is missing, or can't be parsed as JSON, exit with an appropriate error message.
1. If the `-c` or `--config` option is provided, ignore all other options (i.e., a config file overrides other options on the command line).
1. The program should ignore any options in the config file it doesn't recognize.  For example, if the SSG doesn't support stylesheets, ignore a `stylesheet` property.
1. If the config file is missing any options, assume the usual defaults.  For example, use `dist/` as the `output` directory if it isn't specified.

Here are some valid config files to try:

```json
{}
```

```json
{
  "input": "./docs"
}
```

```json
{
  "input": "./docs",
  "output": "./web"
}
```

```json
{
  "input": "./docs",
  "output": "./web",
  "future-feature": "should be ignored for now"
}
```

## Step 1. Pick a Repo to Work in and File an Issue

You are asked to add this new config file feature to another student's SSG repo.  Pick a **new repo** from the [0.1 Submissions list](https://github.com/Seneca-CDOT/topics-in-open-source-2021/wiki/release-0.1#submission), ideally one that you haven't worked on before. You may NOT add it to your own repo. Only one student can add the feature per repo.

Before you begin, check to see if an Issue is already filed for this feature.  If it is, move on to another repo. If not, file a new Issue, letting the owner know what you intend to do, and start talking to them about how you should do it via Slack or in comments in the Issue on GitHub.

NOTE: if you notice two people filing the same issue in your repo, make sure you close the second one as a duplicate of the first.

## Step 2. Create and Work on a Topic Branch

Fork and clone your partner's repo to begin your work.

Create a new topic branch for this work.  If you filed Issue 6, consider naming your branch `issue-6`.  You could also name it `config-file`, the naming is up to you.

Do all of your work on this branch, committing every significant change as you go.

You should also `git push` your branch to your fork on a regular basis.  To do so (substitute your branch name for issue-6):

```sh
$ git push origin issue-6
``` 

The `origin` remote is the repo from which you cloned, and is automatically created when you clone a repo.

You can find your work on GitHub using the appropriate URL for your branch, for example:

https://github.com/{your-username}/{your-fork-repo-name}/tree/{your-branch-name}

## Step 3. Collaborate with the Repo Owner

Throughout the week, as you work on the config file feature, keep in regular contact with the owner of the repo. Don't wait until things are finished to get in touch. You are likely going to run into problems, have questions, or need advice on how they want something handled.  Work in the open and force yourself to communicate and help one another.

To do so, you are encouraged to create a [Draft Pull Request](https://github.blog/2019-02-14-introducing-draft-pull-requests/) at the start of the week and continually add more commits to it as you do your work.  A Draft PR is a work-in-progress, and you can keep updating it until it's ready for review, at which point you can [change its status to "Ready for review"](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review).

## Step 4. Complete the Feature

When you have completed the feature, `commit` and `push` all the changes on your branch to your fork:

```sh
$ git checkout issue-6
$ git push origin issue-6
```

Let the other student know that you're done in the GitHub Issue. [Mark your Draft PR to "Ready for review"](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/changing-the-stage-of-a-pull-request#marking-a-pull-request-as-ready-for-review), and ask the owner of the repo to review and test your code.

## Step 5. Reviewing and Testing via Remotes

When you are reviewing and testing a PR, you often need to both read the code and also test the functionality locally.  We know how to clone a repo, but how do we work with a different repo that we didn't clone? The answer is to add a git remote.

If your repo is being worked on by another student, get the **name of their fork** and **the name of the branch** they are working on.  Next, add them as a remote to your local repo:

```sh
$ git remote add <name-of-student> <https://git-url-of-other-studnet-fork.git>
```

The `https://...git` URL is the same one you'd use to clone this repo. You can name the remote anything you like.  Just remember what you called it.  You can use `git remote` to list your remotes later, if you forget.

Next, `git fetch` their work into your local repo:

```sh
$ git fetch <name-of-student>
```

This will download all the commits and branches in the remote repo to your local repo, but not merge anything (i.e., it's safe to do on any current branch).  Everything they have in their repo is now copied to your git repo.

Next set up a [tracking branch](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches) in your local repo, so you can track the work on their branch (substitute the name of the student and branch):

```sh
$ git checkout -b <branch-name> <name-of-student>/<branch-name>
```

This will create a branch in your repo that points to the same commit as the other student's repo and branch.

Use this branch to review and test their work.  If you notice any issues, or something doesn't work, make comments in the pull request.  Ask the author to fix their work.

NOTE: if you ever need to update your local tracking branch to see new changes that the other student has pushed to their fork, you can do that with `git pull` (assuming tracking branch is called `issue-6`):

```sh
$ git checkout issue-6
$ git pull <name-of-student> issue-6
```

If you have any trouble working with git during this process, make sure you ask for help in Slack.  It is important that you understand how these commands work, so don't skip anything, and don't give up if you're confused!

## Step 6. Merge the Feature When Ready

For the owner of the original repo: once you are satisfied that the feature is complete, and the pull request is done, try merging it manually and pushing to your repo:

```sh
$ git fetch <name-of-student>
# substitute master for main if that is your default branch
$ git checkout main
$ git merge <student-name>/issue-6
$ git push origin main
```

Merging the work and pushing to the main branch should automatically close the pull request.

## Step 7. Write a Blog Post

Write a blog post about the process of working on this new feature using remotes.  First, how did the code itself go?  Did you run into any problems?  How did you tackle the work?  Second, how did it go using git?  Did you find any of it difficult?  How did you get around this?  What would you do differently next time?  What did you learn from the experience?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issue URL     | PR URL | Merge Commit URL on upstream default branch |
|---------------|-------------------------|---------------|--------|-----------------------|
|Example Name   | https://example.com/blog/1 | [10](https://github.com/example/tool-name/issues/10)| [12](https://github.com/owner/repo/pull/12) | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca)  |
Roman Rezinkin | https://dev.to/romanrezinkin/dps909-lab-4-22eh | [Issue #10 Link](https://github.com/a-rokay/static-site-generator/issues/10) | [PR Link](https://github.com/a-rokay/static-site-generator/pull/11) | [Merge Commit URL](https://github.com/a-rokay/static-site-generator/commit/fb0fd7276ca76b6c877e53fa0aea725cb47a981b)
Japneet Kalra | https://dev.to/japneetsingh035/new-ssg-feature-support-config-file-13dl | [13](https://github.com/abatomunkuev/static_site_generator/issues/13) | [14](https://github.com/abatomunkuev/static_site_generator/pull/14) | [861a016](https://github.com/abatomunkuev/static_site_generator/pull/14/commits/861a0166c725c7f6b2cd3604c2839d2fc6a4c93c) 
Tue Nguyen | https://dev.to/tuenguyen2911_67/a-way-to-review-a-pull-request-1hpl | [19](https://github.com/TueNguyen2911/tue-1st-ssg/issues/19) | [20](https://github.com/TueNguyen2911/tue-1st-ssg/pull/20) | [2fbd0b](https://github.com/TueNguyen2911/tue-1st-ssg/pull/20/commits/2fbd0b63b30519dd97bca1a446b725d4543b710d)
Tuan Thanh Tan | https://dev.to/tuanthanh2067/adding-new-feature-for-a-static-site-generator-written-in-javascript-4mhb | [21](https://github.com/hlavu/my-ssg/issues/21) | [22](https://github.com/hlavu/my-ssg/pull/22) | [c235807](https://github.com/hlavu/my-ssg/commit/c235807b83779ae31d4eabd274e084d8a2e5e288)
Minh Quan Nguyen | https://dev.to/mqnguyen/a-different-way-of-reviewing-pull-requests-3fog | [12](https://github.com/mqnguyen5/mini-ssg/issues/12) | [13](https://github.com/mqnguyen5/mini-ssg/pull/13) | [026cf7a](https://github.com/mqnguyen5/mini-ssg/pull/13/commits/026cf7a123abf8373638f4454643a6c10b12c6f4) |
Minsu Kim | [https://dev.to/mkim219/adding-new-ssg-feature-hg9](https://dev.to/mkim219/adding-new-ssg-feature-hg9) | [20](https://github.com/Reza9472/StaticSiteGenerator/issues/20) | [21](https://github.com/Reza9472/StaticSiteGenerator/pull/21) |[6460384](https://github.com/Reza9472/StaticSiteGenerator/commit/6460384e5abd3e45e42f7fe7030596ce9a31a3ed) |
Eugene Chung | [https://ycechung-opensource.blogspot.com/2021/10/osd600-lab-4-git-remote.html](https://ycechung-opensource.blogspot.com/2021/10/osd600-lab-4-git-remote.html) | [16](https://github.com/mkim219/kimchi-ssg/issues/16) | [17](https://github.com/mkim219/kimchi-ssg/pull/17) | [2e8ddd9](https://github.com/mkim219/kimchi-ssg/commit/2e8ddd9e05b86ca18d9fafbe795628cd5530782a)|
Kunwarvir Dhillon | https://dev.to/dhillonks/working-with-remotes-lmf | [#31](https://github.com/DerekJxy/My-First-SSG/issues/31) | [pr #32](https://github.com/DerekJxy/My-First-SSG/pull/32) | [68c5881](https://github.com/DerekJxy/My-First-SSG/commit/68c58812508494e3c8662692a4fb172e44128755) |
Andre Willomitzer | [https://dev.to/andrewillomitzer/git-remote-add-friend-collaborate-git-49l6](https://dev.to/andrewillomitzer/git-remote-add-friend-collaborate-git-49l6) | [14](https://github.com/GMOTGIT/GMOT-SSG/issues/14) | [PR 15](https://github.com/GMOTGIT/GMOT-SSG/pull/15) | [675c6f2](https://github.com/GMOTGIT/GMOT-SSG/pull/15/commits/675c6f272837393bf318101636b111cf583504c4)
| Ahmad Rokay | https://dev.to/ar/using-remotes-lab-4-36mg | [23](https://github.com/roman-rezinkin/RomanStaticSG/issues/23) | [24](https://github.com/roman-rezinkin/RomanStaticSG/pull/24) | [fb0fd72](https://github.com/a-rokay/static-site-generator/pull/11/commits/fb0fd7276ca76b6c877e53fa0aea725cb47a981b)
| Chi Kien Nguyen | https://dev.to/kiennguyenchi/osd600-week-5-lab-4-2h68 | [Issue #19](https://github.com/gusmccallum/GAS-ssg/issues/19) | [PR #20](https://github.com/gusmccallum/GAS-ssg/pull/20) | [806de87](https://github.com/gusmccallum/GAS-ssg/commit/806de878a8eab3a5dfa73d867d70f1265538d3ab)
| Antonio Bennett | https://dev.to/antoniobennett/prs-merges-and-json-b9n | [Issue #15](https://github.com/nguyenhung15913/OSD600-SSG/issues/15) | [PR 17](https://github.com/nguyenhung15913/OSD600-SSG/pull/17) | |
| Francesco Menghi | https://dev.to/menghif/supporting-json-config-file-156j | [15](https://github.com/lyu4321/jellybean/issues/15) | [16](https://github.com/lyu4321/jellybean/pull/16) | [32eed9a](https://github.com/lyu4321/jellybean/commit/32eed9a9e0fc01f6d5ed46a97cb26efc528a2a52) |
| Jia Hua Zou | https://medium.com/@jhzou/new-ssg-feature-support-config-file-255f42308f97 | [#29](https://github.com/sirinoks/SSGNode/issues/29) | [#29](https://github.com/sirinoks/SSGNode/pull/30) | [7e3cab8a](https://github.com/sirinoks/SSGNode/pull/30/commits/7e3cab8a537ba6e117706514db2f4066e19171aa)|
| Gus McCallum | [Blog](https://dev.to/gusmccallum) | [11](https://github.com/kiennguyenchi/potato-generator/issues/11) | [12](https://github.com/kiennguyenchi/potato-generator/pull/12) | [Merge Commit](https://github.com/kiennguyenchi/potato-generator/commit/8ec2a64d6baf65af627b85a94a110067b3ce90c9) |
| Alex Romanova | [Finally a similar code structure!](https://dev.to/sirinoks/finally-a-similar-code-structure-5hh8) | [19](https://github.com/JiaHua-Zou/Jia_SSG/issues/19)| [20](https://github.com/JiaHua-Zou/Jia_SSG/pull/20) | [06a00a3](https://github.com/JiaHua-Zou/Jia_SSG/pull/20/commits/06a00a37701d55a85ea14dc0f83ca696446e4648) |
| Leyang Yu | https://dev.to/lyu4321/working-remotely-in-git-45hb | [Issue 18](https://github.com/irenejoeunpark/ssgApplication/issues/18) | [PR](https://github.com/irenejoeunpark/ssgApplication/pull/19) | [78eedfb](https://github.com/irenejoeunpark/ssgApplication/commit/78eedfbf667ef61cd1f98e68795c1e3633c40740) | 
| Vivian Vu | https://dev.to/vivianvu/osd600-using-git-remote-and-git-merge-for-collaboration-2gid | [21](https://github.com/tuanthanh2067/cv-ssg/issues/21) | [22](https://github.com/tuanthanh2067/cv-ssg/pull/22) | [963f190](https://github.com/tuanthanh2067/cv-ssg/commit/963f19002e1908e851897ff8b5eee667b81f5597) |
| Minh Hang Nguyen | https://dev.to/minhhang107/working-with-git-remote-approving-new-feature-3b26 | [issue 10](https://github.com/mqnguyen5/mini-ssg/issues/12) | [PR URL](https://github.com/mqnguyen5/mini-ssg/pull/13) | [2f3762](https://github.com/mqnguyen5/mini-ssg/commit/2f37621df5fe9739984ee44c67d07b5246b40e6e)  |
|Gustavo Tavares  | [Blog Post](https://dev.to/gmotgit/lab-04-and-git-remote-456e)| [19](https://github.com/MizuhoOkimoto/pajama-ssg/issues/19)| [20](https://github.com/MizuhoOkimoto/pajama-ssg/pull/20) | [7fc38538](https://github.com/MizuhoOkimoto/pajama-ssg/pull/20/commits/7fc385385c9d6fc9fa7f3991c6bf57c85e0979de)  |
| Tuan Phong Nguyen | https://blog.andrewnt.dev/post/osd-600-series-draft-pull | [7](https://github.com/trangntt-016/static-site-generator/issues/7) | [8](https://github.com/trangntt-016/static-site-generator/pull/8) | [85b2f8e](https://github.com/trangntt-016/static-site-generator/commit/85b2f8ebf748ff4b0d32b6be852d8b238b3ba075) |
| Oliver Pham | https://dev.to/oliverpham/working-with-remote-branches-4o10 | [12](https://github.com/Yoda-Canada/Magic-SSG/issues/12) | [13](https://github.com/Yoda-Canada/Magic-SSG/pull/13) | [8f4d10c](https://github.com/Yoda-Canada/Magic-SSG/commit/8f4d10c) |
| Roxanne Lee | https://medium.com/@Roxanne.Lee/lab-4-git-remote-bf087345f1bd | [13](https://github.com/rclee91/SiteGen/issues/13) | [14](https://github.com/rclee91/SiteGen/pull/14) | [e1d73bf](https://github.com/rclee91/SiteGen/commit/e1d73bf) |
| Trang Nguyen | https://tracy016.medium.com/osd600-git-remotes-git-revert-8d1cb6fb70a | [11](https://github.com/dbelokon/glazed-donut/issues/11) | [12](https://github.com/dbelokon/glazed-donut/pull/12) | [72f154d](https://github.com/dbelokon/glazed-donut/commit/72f154dd19998692e101669b17e5dd48589cfceb)|
| Joshua Li | https://dev.to/jli/working-on-another-repo-1h0h | [12](https://github.com/ritikbheda/commandline-ssg/issues/12) | [13](https://github.com/ritikbheda/commandline-ssg/pull/13) | [Merge](https://github.com/ritikbheda/commandline-ssg/commit/f75cc89bad874c921bffaa391c22f2eab77b838f) |
| Jun Song | [My blog (,, ･∀･)ﾉ゛](https://dev.to/juuuuuuun/about-lab-4-1521) | [issue-14](https://github.com/nguyenhung15913/OSD600-SSG/issues/14) | [PR for issue-14](https://github.com/nguyenhung15913/OSD600-SSG/pull/18) | [Merge](https://github.com/nguyenhung15913/OSD600-SSG/pull/18/commits/235ee154ecd4b6d14cf778fd4b085a71b94b2bb4) |
| Kevan Yang | https://dev.to/pandanoxes/lab-4-adding-config-option-for-other-student-repo-44aj | [issue #15](https://github.com/lmpham1/cool_ssg_generator/issues/15) | [PR #16](https://github.com/lmpham1/cool_ssg_generator/pull/16) | [870e5ad](https://github.com/lmpham1/cool_ssg_generator/commit/870e5adf19ea964498d750cdb8585ff9d0351c06) |
| Tengzhen Zhao | [my blog](https://dev.to/yodacanada/lab4-using-git-remotes-and-merges-on-some-code-changes-o8g) | [issue 16](https://github.com/oliver-pham/silkie/issues/16) | [PR 17](https://github.com/oliver-pham/silkie/pull/17) | [Merge](https://github.com/oliver-pham/silkie/pull/17/commits/a03a8cdf6a91a45c65ff36d35066c960d30999b7) |
| Reza Poursafa | https://medium.com/@rezapscodes/osd600-git-remotes-a83b23a0e6fe | [17](https://github.com/dhillonks/cli-ssg/pull/18) | [PR for 17](https://github.com/dhillonks/cli-ssg/pull/18) | [1741f2c](https://github.com/dhillonks/cli-ssg/pull/18)
| Xiongye Jiang| https://dev.to/derekjxy/new-ssg-feature-478o | [35 - Own Repo](https://github.com/DerekJxy/My-First-SSG/issues/35) | [PR - Own Repo](https://github.com/DerekJxy/My-First-SSG/pull/34/files)  | [Merge - Own Repo](https://github.com/DerekJxy/My-First-SSG/commit/840d6ea9b09e005d55b9ddfcd7e82be3d2a511e9)
| Luigi Zaccagnini| Future Blog | [11](https://github.com/tcvan0707/txt2html/issues/11) | [12](https://github.com/tcvan0707/txt2html/pull/12)  | 
| Thanh Cong Van | https://dev.to/tcvan0707/new-feature-for-static-site-generator-in-javascript-4d8 | [Issue #11](https://github.com/LuigiZaccagnini/octo/issues/11) | [PR #12](https://github.com/LuigiZaccagnini/octo/pull/12) | [bbb930e](https://github.com/LuigiZaccagnini/octo/commit/bbb930e68627a64135b6e1f1ec32d736e3b81276) |
| Andrei Batomunkuev | https://medium.com/@andreibatomunkuev/working-with-git-remote-b38f78ce8bb8 | [9](https://github.com/aserputov/qck-ssg-final/issues/9) | [10](https://github.com/aserputov/qck-ssg-final/pull/10) | [Merge](https://github.com/abatomunkuev/static_site_generator/commit/861a0166c725c7f6b2cd3604c2839d2fc6a4c93c) | 
| Hung Nguyen | https://dev.to/nguyenhung15913/new-feature-has-been-added-and-working-via-remotes-14oe | [Issue-11](https://github.com/juuuuuuun/jun-ssg/issues/14) | [PR](https://github.com/juuuuuuun/jun-ssg/pull/16) | [Issue-14](https://github.com/nguyenhung15913/OSD600-SSG/pull/18) |
| Jiyun Jung | https://dev.to/jjung99/adding-new-feature-using-remotes-598a | [Issue-24](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/issues/24) | [PR#25](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/pull/25) |[Merge Pending](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/689757bb3ae592ddc0fd9f3debc2fa269473c03b) |
| Diana Belokon | [blog](https://dev.to/belokond/experience-working-with-remote-repos-7ie) | [15](https://github.com/menghif/dodo-SSG/issues/15) | [16](https://github.com/menghif/dodo-SSG/pull/16) | [merged](https://github.com/menghif/dodo-SSG/commit/77d8b098136f73f6a8ef93b80ab1f0d65478f4d2) |
| Anatoliy Serputov | https://medium.com/@aserputov/osd-lab-4-79b7318be78c | [Issue-18](https://github.com/japneetsingh035/ModernSSG/issues/18) | [PR](https://github.com/japneetsingh035/ModernSSG/pull/19) | [05b30eb](https://github.com/aserputov/qck-ssg-final/pull/10/commits/05b30ebd4ef0c8717af2d03fdd74e0b617920c49) |
| Le Minh Pham | [Lab 4 Blog](https://medium.com/@lmpham1/dps909-more-practice-with-testing-and-merging-pull-requests-on-github-c0f4e89fa2a1) | [My Issue](https://github.com/Loran-l/txt-to-html-converter/issues/10) | [My PR](https://github.com/Loran-l/txt-to-html-converter/pull/11) | [Merge commit](870e5adf19ea964498d750cdb8585ff9d0351c06) |
Mizuho Okimoto | [Open Source: git remotes and merges](https://dev.to/okimotomizuho/open-source-git-remotes-and-merges-166b) | [Issue-14](https://github.com/AndreWillomitzer/textToHTML_V2/issues/14) | [PR 15](https://github.com/AndreWillomitzer/textToHTML_V2/pull/15) | [04a71d5](https://github.com/MizuhoOkimoto/pajama-ssg/pull/20)|
|Amasia Nalbandian  | [A lil' rusty](https://dev.to/amasianalbandian/a-lil-rusty-301i) | [10](https://github.com/JerryHue/yassgy/issues/10)| [11](https://github.com/JerryHue/yassgy/pull/11) | [2eff94e](https://github.com/JerryHue/yassgy/commit/2eff94e7aebf358730edf8eff99b91b4c16bb558) 
| Ritik Bheda | [Blog post](https://dev.to/ritikbheda/adding-config-option-in-other-student-repo-44cg) | [Issue](https://github.com/ycechungAI/cmd-ssg/issues/38)| [PR](https://github.com/ycechungAI/cmd-ssg/pull/39) | [merge commit](https://github.com/ycechungAI/cmd-ssg/commit/745fe12e94836acf9ef7bc237cc2bf50af699896)
 | James Mai | [Blog post](https://dev.to/beamazedvariable/week-5-git-getting-consfusing-in-a-good-way-59gl) | [Issue #13](https://github.com/DukeManh/OSD_SSG/issues/13)| [PR #14](https://github.com/DukeManh/OSD_SSG/pull/14/files) | [merge commit](https://github.com/DukeManh/OSD_SSG/pull/14/files)
| Emily Phan | [Blog](https://dev.to/hphan9/submitting-pr-2adb) | [Issue #8](https://github.com/Qiwen-Yu/TextHTMLPress/issues/8) | [PR](https://github.com/Qiwen-Yu/TextHTMLPress/pull/9) |[Merge commit] () |
| Gerardo Enrique Arriaga Rendon | [The Intricacies of Remote Repos](https://dev.to/jerryhue/the-intricacies-of-remote-repos-2fg1) | [Accept a configuration file through --config](https://github.com/AmasiaNalbandian/static-site-generator/issues/20) | [Add support to read a JSON config file](https://github.com/AmasiaNalbandian/static-site-generator/pull/21) | [090f2c8](https://github.com/AmasiaNalbandian/static-site-generator/commit/090f2c87de6f4344942d4d88c3f2990e280c2570)|
| Duc Bui Manh | [blog](https://medium.com/@manhducdkcb/osd600-week-4-131a286b3dba) | [#12](https://github.com/BeAmazedVariable/TS-SSG/issues/12) | [ #13](https://github.com/BeAmazedVariable/TS-SSG/pull/131) | [17b11cc](https://github.com/BeAmazedVariable/TS-SSG/commit/17b11ccc0ee8a443b6e9eff2170fee8ce66c47a0) |
|Suhhee Kim|[Blog Post](https://dev.to/suhhee1011/get-information-from-json-file-and-test-on-other-s-branch-2a5b)|[Issue#10](https://github.com/jjung99/a1-ssg/issues/10)|[PR](https://github.com/jjung99/a1-ssg/pull/11/)|[Merge commit (Partner needs to work on it)](https://github.com/jjung99/a1-ssg/pull/11/)|
|Andrew Tassone|[Blog Post](https://dev.to/drew5494/drafting-my-first-pull-request-7gg)|[Issue 15](https://github.com/joshuali7536/LennahSSG/issues/15)|[PR](https://github.com/joshuali7536/LennahSSG/pull/16)| [Merge commit](https://github.com/joshuali7536/LennahSSG/pull/16)
| Qiwen Yu | [Blog](https://dev.to/qiwenyu/additional-config-feature-for-my-ssg-program-7a9)| [issue15](https://github.com/hphan9/shinny-ssg/issues/15) | [PR](https://github.com/hphan9/shinny-ssg/pull/16) | [Merge commit](https://github.com/hphan9/shinny-ssg/pull/16/commits/ebdd29240b8c8d1e82927c405492f3b6903f7aae) |
| Irene Park | [Blog Post](https://dev.to/irenejoeunpark/working-with-git-remotes-1mkp) | [Issue21](https://github.com/Kevan-Y/text-ssg/issues/21) | [PR](https://github.com/Kevan-Y/text-ssg/pull/23) | [Merge Commits](https://github.com/Kevan-Y/text-ssg/pull/23/commits)|