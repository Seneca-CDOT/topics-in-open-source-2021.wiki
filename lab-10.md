# Lab 10

## Due Date

Friday November 26 by Midnight.

## Overview

This week we are looking at software releases and getting our code into the hands of users.  GitHub is great for developers, but users don't want to have to clone and build your project to run it locally.  We need to provide a release that can be easily installed and run.

This lab will help you learn to work with and set up the following:

- general concepts and terminology of software releases
- git tags
- package managers
- user testing

For this lab you will are asked to work on your own SSG project, but you're welcome to help each other as needed. 

**NOTE: this final lab provides fewer defined steps and requires more research on your part. This is partly due to the fact that different languages and platforms have different approaches and technologies (i.e., there isn't a simple answer to "how do I release my code?"), and partly as a way for me to test your skills as we wrap up our time together in the course.  Remember that open source is fundamentally about community, and you can and should collaborate with your peers on a solution.** 

## Step 1: Choose a Package and Release Method

Modern software releases rely on package managers and centralized package repositories.  Each technology ecosystem has a slightly different way of doing it, but the concepts are the same:

1. create a reproducible, automated build
1. use some variant of [semantic versioning](https://semver.org/) to precisely identify and communicate the version
1. use `git` and tags to log releases in project history
1. add "package" file(s) of some kind, identifying dependencies and which files should be included
1. upload to a central repository for shared hosting of the release

Depending on the language and ecosystem you are using, here are some recommended approaches to creating your release:

* Node.js: [use npm](https://docs.npmjs.com/packages-and-modules/contributing-packages-to-the-registry)
* Python: [use PyPI](https://packaging.python.org/tutorials/packaging-projects/) or [poetry](https://python-poetry.org/)
* Java: [use Maven Central](http://tutorials.jenkov.com/maven/publish-to-central-maven-repository.html)
* C#: [use NuGet](https://docs.microsoft.com/en-us/nuget/create-packages/overview-and-workflow)
* Go: [use pkg.go.dev](https://pkg.go.dev/)
* C++: use one of [vcpkg](https://github.com/Microsoft/vcpkg) or [conan](https://conan.io/) or [build2](https://build2.org/)
* Rust: use [crates.io](https://doc.rust-lang.org/cargo/reference/publishing.html)

*NOTE: If you need/want to use something other than these, that's also fine.  Please speak with me to discuss your thinking. It's probably OK, but I want to help you avoid any problems.*

Once you have made your choice, begin reading the docs for your chosen package format and registry.

## Step 2: Implement Packaging Steps

Based on your research in step 1, begin to implement your release requirements.  This may mean adding more to your build system, writing scripts, creating new files, moving existing files into a new structure, adding dependencies, etc.

As you work, keep track of everything you needed to do in order to setup the necessary requirements for your release.  These steps, along with all your research and learning, should all go in your final blog post.

## Step 3: Tag your Release

Refresh your memory about how [git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging) work.  While we use branches to record our position in a moving line of development, tags allow us to fix a point in the past that we can easily revisit in the future.  We want to be able to easily find the 1.0.0 version of our code, as well as the 1.0.1 version, and neither should ever change once we've made them.

Practice creating some tags.  To begin, try creating an [Annotated Tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging#_annotated_tags) for v0.9.0.  Later, when you do your actual release, you can use `v1.0.0`. 

When you are done creating tags on `main` you can use `git push --follow-tags` to push them to GitHub.

## Step 4: Do a Release

Once you have your release process figured out, have setup your project to support your chosen package registry, and understand how to tag, it's time to do a release.

Create a `v1.0.0` release of your project, and submit it to your chosen package registry.  If you make a mistake, don't panic!  Simply fix your mistake and do another release using a PATCH update (e.g., `v1.0.1`).

Do as many releases as you need to get this right.

## Step 5: Update Your Docs

Now that your software can be used via a package registry, you need to update your `README.md` file to give full instructions on using your code.  Re-read your `README.md` and update all the information about how to download and install your project from a user's perspective.

To do this, try setting up a new project that uses your code via the package registry.  Make sure you are able to get it working locally using your instructions.

Once you are done, commit and push these changes to your origin.

## Step 6: User Testing

Now it's time to see what happens when someone else tries to install and use your code via the package registry.  Find someone who is willing to test your project.  It can be someone in the course, or a friend not taking this course.  I would recommend that you choose a fellow developer, though, so you don't have to explain the basics of using your chosen programming language, tools, or ecosystem.

Setup a call with your friend over MS Teams, Zoom, or some other communication platform and get them to share their screen with you.  Now point them at your `README.md` file.  Ask them to read the instructions and try to follow what they say.  Also, ask them to narrate what they are doing as they do it so that you can take notes.  Their goal is to use your project on their machine.

**NOTE: try to observe but not guide them beyond what your README says.  If the README is unclear, you can help them, but make notes about problems they encountered and corrections you need to make.**

When they are done, ask them for feedback about the process and any things that they found difficult or missing.  Make notes so you can update your README.  

## Step 7. Update Developer Docs to Include User Testing Feedback

Based on the feedback you got in the previous step, update your README so that it includes the necessary information a user would need to install and use your project. You may also find that you need to update your release to include files, dependencies, or otherwise modify what a user installs.

When you have updated your README, push it to GitHub.

## Step 8. (Optional) Automate your Release Process with GitHub Actions

Just as you did with automating your tests, you can also automate your release process via GitHub Actions.  Depending on your chosen package registry, research and implement the steps necessary to automate a new release whenever you push a new tag to your `main` branch.

## Step 9: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which release tool and package registry did you choose?  Provide links to everything you mention.
- What was the process for creating a release?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did you learn while doing your release?  Did you have any "aha!" moments or get stuck?
- How much did you have to alter your code, files, build, etc. to use the chosen package format and registry?
- How did the User Testing session with your partner go?  Describe what it was like, where they got stuck, and how you corrected the problems.
- How do users install and use your project now that it has been released?  Provide links and some instructions.

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Your Release on the chosen Package Registry (URL)   |
|---------------|-------------------------|-----------------------------------------------------|
| Tuan Phong Nguyen | [Blog](https://blog.andrewnt.dev/post/osd-600-lab-10) | [Nuget](https://www.nuget.org/packages/andrewnt219.paper/) |
| Anatoliy Serputov | [Blog](https://medium.com/@aserputov/this-blogpost-will-help-you-to-answer-these-questions-%EF%B8%8F-f0f0d5cfc9b0) | [NPM](https://www.npmjs.com/package/qck-ssg-final) |
| Ahmad Rokay | [Blog](https://dev.to/ar/packaging-and-releasing-lab-10-3gcl) | [PyPI](https://pypi.org/project/ssg-a-rokay/) |
| Minsu Kim | [Blog](https://dev.to/mkim219/ssg-release-2m7n) | [NuGet](https://www.nuget.org/packages/Kimchi-ssg/1.0.3) |
| Roman Rezinkin | [Blog](https://dev.to/romanrezinkin/dps909-lab-10-52l5) | [PyPi](https://pypi.org/project/staticsg-rrezinkin/1.0.5/) |
| Tuan Thanh Tan | [Blog](https://dev.to/tuanthanh2067/publishing-my-package-to-npm-4f22) | [NPM](https://www.npmjs.com/package/cv-ssg) |
| Duc Bui manh   | [Blog](https://dev.to/dukemanh/publish-a-cli-project-to-npm-10mc) | [NPM](https://www.npmjs.com/package/osd_ssg) |
| Chi Kien Nguyen | [Blog](https://dev.to/kiennguyenchi/first-time-using-conan-to-release-software-4l0m) | [Conan](https://gitlab.com/kiennguyenchi/potato-generator/-/packages/3923658) |
| Kunwarvir Dhillon | [Blog Post](https://dev.to/dhillonks/releasing-and-publishing-through-npm-24) | [npm](https://www.npmjs.com/package/cli-ssg) |
| Jiyun Jung | [Blog](https://dev.to/jjung99/release-my-first-project-346b) | [NPM](https://www.npmjs.com/package/a1-ssg) |
| Andre Willomitzer | [Blog](https://dev.to/andrewillomitzer/publishing-my-first-npm-package-38ad) | [npm link](https://www.npmjs.com/package/texttohtmlv2) |
| Francesco Menghi | [Blog](https://dev.to/menghif/first-npm-release-34ni) | [NPM](https://www.npmjs.com/package/static-dodo) |
| Gustavo Tavares          | [Blog 😃 ](https://dev.to/gmotgit/now-you-can-install-gmot-ssg-4i22)     | [npm](https://www.npmjs.com/package/gmot-ssg) |
| Luigi Zaccagnini | [Blog](https://dev.to/luigizaccagnini/publishing-octo-to-npm-3l0g) | [npm](https://www.npmjs.com/package/octo-ssg) |
| Kevan Yang | [Blog✨](https://dev.to/pandanoxes/lab-10-time-to-release-2oe9) | [npm](https://www.npmjs.com/package/text-ssg) |
| Joshua Li | [Blog](https://dev.to/jli/releasing-lennah-49p3) | [conan](https://gitlab.com/joshuali7536/LennahSSG/-/packages/3940266) |
| Qiwen Yu | [Blog](https://dev.to/qiwenyu/release-the-texthtmlpress-package-to-pypi-3o7d) | [PyPI](https://pypi.org/project/TextHTMLPress/1.0.1/) |
| Xiongye Jiang | [Blog](https://dev.to/derekjxy/npm-package-3929) | [NPM](https://www.npmjs.com/package/my-first-ssg-1) |
| Reza Poursafa | [Blog](https://medium.com/@rezapscodes/publishing-package-from-my-static-site-generator-app-a06126232753) | [NPM](https://www.npmjs.com/package/reza-ssgapp) |
| Le Minh Pham | [Blog Post](https://medium.com/@lmpham1/dps909-publishing-my-ssg-to-pypi-2fff3186f400) | [PyPI](https://pypi.org/project/cool-ssg-lmpham1/) |
| Mizuho Okimoto | [Blog Post](https://dev.to/okimotomizuho/release-npm-package-with-a-tag-5b2j) | [NPM](https://www.npmjs.com/package/pajama-ssg) |
| Oliver Pham | [Blog Post](https://dev.to/oliverpham/publish-a-python-project-in-5-steps-12hm) | [PyPI](https://pypi.org/project/silkie/) |
| Gus McCallum | [Blog Post](https://dev.to/gusmccallum/how-to-package-a-project-with-conan-594g) | [conan](https://gitlab.com/gusmccallum/GAS-ssg/-/packages/3940930) |
| Eugene Chung | [Blog Post](https://ycechung-opensource.blogspot.com/2021/11/lab-10-software-release.html) | [NPM](https://www.npmjs.com/package/@ycechung/cmd-ssg) |
| Leyang Yu | [Blog Post](https://dev.to/lyu4321/publishing-my-first-npm-package-5g7e) | [NPM](https://www.npmjs.com/package/jellybean) |
| Japneet Singh Kalra | [Blog Post](https://dev.to/japneetsingh035/creating-command-line-tool-using-swift-package-manager-ooa) | [SPM](https://www.swift.org/package-manager/) |
| Suhhee Kim | [Blog Post](https://dev.to/suhhee1011/create-npm-package-feat-last-lab-5430) | [NPM](https://www.npmjs.com/package/create-ssg) |
| Jun Song | [Blog Post](https://dev.to/juuuuuuun/wa-my-api-on-the-npm-1i94) | [NPM](https://www.npmjs.com/package/jun-ssg) |
| Amasia Nalbandian | [Creating Tags and Releases using NPM](https://dev.to/amasianalbandian/creating-tags-and-releases-using-npm-2nnh) | [nlb-ssg](https://www.npmjs.com/package/nlb-ssg) |
| Tengzhen Zhao | [Blog](https://dev.to/yodacanada/lab10-packaging-and-releasing-ssg-mg) | [PyPI](https://test.pypi.org/project/magic-ssg/) |
| Minh Quan Nguyen | [Blog](https://dev.to/mqnguyen/publishing-a-project-to-npm-2b9k) | [npm](https://www.npmjs.com/package/mini-cli-ssg) |
| Hung Nguyen | [Blog](https://dev.to/nguyenhung15913/first-npm-package-eh1) | [npm](https://www.npmjs.com/package/osd600-ssg) |
| Roxanne Lee | [Blog](https://medium.com/@Roxanne.Lee/packaging-and-release-4a67b5cb82a9) | [npm](https://www.npmjs.com/package/osd-sitegen) |
| Thanh Cong Van | [Blog](https://dev.to/tcvan0707/osd600-lab-10-publishing-my-package-5b6k) | [npm](https://www.npmjs.com/package/txt2html_version2) |
| Emily Phan | [Blog](https://dev.to/hphan9/publishing-shinny-ssg-nuget-package-13o) | [Nuget](https://www.nuget.org/packages/shinny_ssg/) |
| Vivian Vu | [Blog](https://dev.to/vivianvu/osd600-publishing-my-ssg-to-npm-52le) | [npm](https://www.npmjs.com/package/ssg-cli) |
| Minh Hang Nguyen | [Blog](https://dev.to/minhhang107/publishing-my-first-package-1pf3) | [npm](https://www.npmjs.com/package/mh-ssg) |
| Andrei Batomunkuev | [Blog](https://medium.com/@andreibatomunkuev/packaging-tool-release-c564afe9ad9a) | [PYPI](https://pypi.org/project/fast-ssg/)
| Andrew Tassone | [Blog](https://dev.to/drew5494/the-great-site-generator-v10-release-84p) | [Conan](https://gitlab.com/drew5494/the-great-site-generator/-/packages/3942572)
| Trang Nguyen | [Blog](https://tracy016.medium.com/osd600-releasing-a-project-on-maven-central-87517ce309ab) | [maven](https://search.maven.org/artifact/io.github.trangntt-016/jssg)
| Alex Romanova | [Blog](https://dev.to/sirinoks/ssgnode-release-4e85) | [npm](https://www.npmjs.com/package/ssgnode)
| Diana Belokon | [Blog](https://dev.to/belokond/releasing-glazed-donut-to-the-world-jhk) | [GitHub](https://github.com/dbelokon/glazed-donut/releases) |
| Gerardo Enrique Arriaga Rendon | [Blog](https://dev.to/jerryhue/publishing-yassgy-to-cratesio-14od) | [crates.io](https://crates.io/crates/yassgy) |
| James Mai | [Blog](https://dev.to/beamazedvariable/lab-10-release-my-tool-on-npm-28ah) | [ts_ssg](https://www.npmjs.com/package/ts_ssg)| 
