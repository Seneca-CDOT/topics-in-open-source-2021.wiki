# Lab 9

## Due Date

Friday November 19 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of Continuous Integration Pipelines and Test Automation. We will build on the work you did writing tests in Lab 8, and use automated ways to run our tests, and systems to continually guarantee that these tests are run before we merge or ship new versions.

**NOTE: I highly recommend watching this week's video lectures before you start this lab.**

This lab will help you learn to work with [GitHub Actions Workflows](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions), and also learn about test coverage.

## Step 2: Add Continuous Integration

### What is CI?

Our test framework has been integrated and we've written a number of tests, but so far they only run if you remember to run them.  Developers are human and make mistakes.  It's easy to forget to run the tests before pushing new code or merging a pull request.  What if that new code breaks our tests?

A central idea of testing on a large project is that no developer is ever allowed to **break the main branch**.  If someone's changes would break the tests, we can't merge them; if we do, we'll introduce a bug that will derail the work of other developers on the project until it gets fixed, and also affect users.

To help us keep the default branch working at all times, we need to add Continuous Integration (aka CI) to our project.  CI is a method whereby we build and run our tests (i.e., integrate everything in our project) automatically whenever anything is pushed to the repo, or a new pull request is made.  With CI we do this *continually* and ideally on every change.  This lets us monitor the effect of a given change and assess its quality.  

For CI to work, we need dedicated machines to be available to checkout our code, build it, and run our tests.  We could set up our own machines and have them listen for various events on GitHub in order to trigger a build; or we can use any number of existing CI cloud providers who will do this for us.  Many of these are free for open source developers.

### GitHub Actions

GitHub provides its own CI service called [GitHub Actions](https://github.com/features/actions).  Actions allow us to automate workflows in response to events in a GitHub repo (e.g., merging to main, creating a pull request, etc).

We can [add a GitHub Action via the GitHub UI for our repo](https://docs.github.com/en/free-pro-team@latest/actions/guides/setting-up-continuous-integration-using-workflow-templates).  Doing so will create a new file [YAML file](https://learnxinyminutes.com/docs/yaml/) with information about when to trigger the action, and which steps to perform.

You can read more about how to create a CI workflow for your language using these GitHub guides:

* [Building and testing Node.js](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-nodejs#running-on-a-different-operating-system)
* [Building and testing Python](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-python)
* [Building and testing Java with Maven](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-maven), [Building and testing Java with Gradle](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-gradle), or [Building and testing Java with Ant](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-java-with-ant)
* [Building and testing .NET](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-net)
* [Building and testing Swift](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-swift)

There are also [starter workflow files for many other languages](https://github.com/actions/starter-workflows/tree/main/ci), including [dotnet core](https://github.com/actions/starter-workflows/blob/main/ci/dotnet-core.yml), [C/C++](https://github.com/actions/starter-workflows/blob/main/ci/c-cpp.yml), [Rust](https://github.com/actions/starter-workflows/blob/main/ci/rust.yml), [Go](https://github.com/actions/starter-workflows/blob/main/ci/go.yml), etc.

### Create a GitHub Actions Workflow

In your repo, create a GitHub Actions Workflow that runs your tests.  It should be triggered `on` any `push` to your default branch (e.g., `main`), and for any `pull_request` to your default branch.  You can add, edit, and commit the file directly in GitHub.  When you do, it should trigger a build that you can inspect in the Actions tab of your repo.

NOTE: if you commit the `.yml` workflow file via the GitHub web page, make sure you `git pull origin master` to your local repo so that you also get this change on your local machine's repo!

## Step 3. Create a Pull Request to Test your CI

To make sure that our CI workflow is correct, we'll try creating a pull request against our own repo.

Pick a third area of your code that needs some tests, for example another function.  Create a new branch for this work (e.g., `add-more-tests`) and write your new tests.  Use your coverage tool to help you know when you've done enough work.

When all of your tests are passing, commit your new test cases to the `add-more-tests` branch, and push this branch to your `origin` (don't merge it to master):

```sh
$ git push origin add-more-tests
```

When this completes, git will let you create a new Pull Request (or you can do it manually via the GitHub UI).  Create a pull request from your `add-more-tests` branch to your `main` branch.

NOTE: this might seem odd to you--why would I ever make a pull request to my own repo?  As strange as this sounds, it's often done in projects where a community of developers is working, and one of the people owns the repo.  This allows the owner to also have their code reviewed and go through CI.

In GitHub, make sure your pull request has [triggered your CI workflow](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow), and you have a report of whether it is running, passed, or failed.  If you don't see this in the pull request, something is wrong in Step 6, and you should go back to investigate.

If you do see your CI workflow being run, congratulations!  Try making another commit that breaks the tests (e.g., make a new commit on your branch that breaks the logic in your function, so the tests will fail).  Push this broken commit to GitHub and watch your CI build to make sure it fails as you expect.  Go and inspect the workflow's logs to see the error message that your tests produced.  Does it make sense to you?

Once you can confirm that a failed test will break your CI workflow, and know how to inspect the logs, make another change to fix the failing test and push it.  Confirm that this change fixes the CI and everything is green.

Once you have successfully passed, failed, and passed CI again, go ahead and merge your pull request to master.

## Step 4. Add Tests to Another Project

Now that you've done all the hard work of setting up automated tests, code coverage, and CI, you might as well include more more tests!

For this step, find a partner in the class and send each other a pull request that adds one more test case to their project.  If you're feeling brave, pick a partner that uses a different language/framework than you.  It's great to get experience writing tests in different environments.

Work with your partner to figure out which function or file you should add tests for, and read their `CONTRIBUTING.md` document to learn how to use their testing tools.  If anything is unclear to you, file issues to have the owner improve their repo's documentation.

Do all of your work in a separate branch and send a pull request when you are finished and the tests run locally.  Make sure that GitHub's CI runs the pull request's new tests and passes before this gets merged.  If anything fails or needs fixing, do that in the pull request by adding more commits.

## Step 5. (Optional) Integrate your Linter to the CI Workflow

In the same way that we added automated testing to our CI workflow, you can also add a command line script to run your linter and other static analysis tools.  You might do this by overloading your `test` script to call both the linter and your test runner one after the other; or you might add a dedicated script just for the linter.

Many projects run linters before the automated tests, and a successful CI build will mean passing all lint and test conditions.  This is done to help developers remember to run the linting steps, and avoid merging silly typos and bugs that could be easily caught at development time.  It also reduces the amount that a reviewer has to do, since they know that linting and test cases are being checked by the CI machines.

## Step 6: Write a Blog Post

When you have completed all of the required steps above, please write a detailed blog post.  In your post, discuss the following:

- How did you set up your GitHub Actions CI Workflow?  What did the YAML for this workflow look like?
- How did your partner's repo and testing setup differ from yours?  What was it like writing tests for a project you didn't create?
- What do you think of CI now that you've set it up for yourself?

When you have completed all the requirements above, please add your details to the table below.

| Name | Blog Post (URL)| Your Repo's Successful GitHub Actions Run (URL)| Testing PR to Another Repo |
|------|----------------|------------------------------------------------|----------------------------|
| Roman Rezinkin | [Blog Post](https://dev.to/romanrezinkin/dps909-lab-9-4gha) | [Successful Github Actions Run](https://github.com/roman-rezinkin/RomanStaticSG/runs/4205806496?check_suite_focus=true) | https://github.com/a-rokay/static-site-generator/pull/24 |
| Minsu Kim | [Blog Post](https://dev.to/mkim219/ci-test-automation-1oja) | [Github Actions Run](https://github.com/mkim219/kimchi-ssg/runs/4262839206?check_suite_focus=true) | [Testing PR](https://github.com/ycechungAI/cmd-ssg/pull/51) |
| Ahmad Rokay | [Blog Post](https://dev.to/ar/github-actions-lab-9-37d7) | [Github Actions Run](https://github.com/a-rokay/static-site-generator/actions/runs/1463410114) | [Testing PR](https://github.com/roman-rezinkin/RomanStaticSG/pull/29) |
| Eugene Chung | [Blog Post](https://ycechung-opensource.blogspot.com/2021/11/lab-9-adding-github-actions-ci.html) | [Github Actions Run](https://github.com/ycechungAI/cmd-ssg/runs/4226654054?check_suite_focus=true) | [Testing Xiongye's SSG](https://github.com/DerekJxy/My-First-SSG/pull/38) |
| Roxanne Lee | [Blog Post](https://medium.com/@Roxanne.Lee/lab-9-f249539ded70) | [Github Actions Run](https://github.com/rclee91/SiteGen/actions/runs/1473093003) | [Testing PR on QckStaticSiteGenerator](https://github.com/aserputov/QckStaticSiteGenerator/pull/16)|
| Chi Kien Nguyen | [Blog Post](https://dev.to/kiennguyenchi/set-up-github-action-add-test-to-partners-repo-3kcj) | [Github Actions Run](https://github.com/kiennguyenchi/potato-generator/runs/4242038652?check_suite_focus=true) | [Testing PR](https://github.com/gusmccallum/GAS-ssg/pull/24) |
| Diana Belokon | [Blog Post](https://dev.to/belokond/first-exposion-to-rust-in-yassgy-o72) | [Github Actions Run](https://github.com/dbelokon/glazed-donut/actions/runs/1478237694) | [Testing PR](https://github.com/JerryHue/yassgy/pull/19) |
| Kunwarvir Dhillon | https://dev.to/dhillonks/adding-ci-through-github-actions-3e18 | [Successful GitHub Actions Run](https://github.com/dhillonks/cli-ssg/actions/runs/1479893345) | [Testing PR to GMOT-SSG](https://github.com/GMOTGIT/GMOT-SSG/pull/21) |
| Trang Nguyen | https://tracy016.medium.com/osd600-ci-cd-for-java-maven-using-github-actions-80f21e76167e | [Github Actions Run](https://github.com/trangntt-016/static-site-generator/actions) | [Testing PR](https://github.com/mkim219/kimchi-ssg/pull/24) |
| Tuan Thanh Tan | [Blog Post](https://dev.to/tuanthanh2067/adding-github-actions-ci-workflow-429p) | [Github Actions Run](https://github.com/tuanthanh2067/cv-ssg/actions) | [Testing PR](https://github.com/hlavu/my-ssg/commit/e3d30642a4a1c496207b88489cbfad44a554bb19) |
| Jun Song | [Blog Post]() | [Github Actions Run]() | [Testing PR]() |
| Thanh Cong Van | [Blog Post](https://dev.to/tcvan0707/osd600-lab-9-4nd8) | [Github Actions Run](https://github.com/tcvan0707/txt2html/actions)| [Testing PR](https://github.com/LuigiZaccagnini/octo/pull/18)|
| Kevan Yang | [Blog Post](https://dev.to/pandanoxes/lab-9-github-actions-workflow-joi) | [Github Actions Run](https://github.com/Kevan-Y/text-ssg/actions/runs/1473358030) | [Testing PR](https://github.com/AndreWillomitzer/textToHTML_V2/pull/20) |
| Minh Hang Nguyen | [Blog Post](https://dev.to/minhhang107/adding-continuous-integration-github-actions-n1m) | [Github Actions Run](https://github.com/minhhang107/mh-ssg/runs/4207994430?check_suite_focus=true) | [Testing PR](https://github.com/lyu4321/jellybean/pull/32) |
| Japneet Singh Kalra | [Blog Post](https://dev.to/japneetsingh035/working-with-github-actions-ci-workflow-swift-programming-3po3) | [Github Actions Run](https://github.com/japneetsingh035/ModernSSG/runs/4262085267?check_suite_focus=true) | [Testing PR](https://github.com/sirinoks/SSGNode/pull/34) |
| Tengzhen Zhao | [Blog Post](https://dev.to/yodacanada/lab9-continuous-integration-pipelines-and-test-automation-5f30) | [Github Actions Run](https://github.com/Yoda-Canada/Magic-SSG/pull/21) | [Testing PR](https://github.com/oliver-pham/silkie/pull/30)  |
| Anatoliy Serputov | [Blog Post](https://medium.com/@aserputov/github-actions-613c2af340b5) | [Github Actions Run](https://github.com/aserputov/QckStaticSiteGenerator/actions/runs/1479142189) |[Testing PR](https://github.com/rclee91/SiteGen/pull/26)  |
| Leyang Yu | [Blog Post](https://dev.to/lyu4321/adding-continuous-integration-to-a-project-13a8) | [Github Actions Run](https://github.com/lyu4321/jellybean/actions/runs/1465036097) | [Testing PR](https://github.com/minhhang107/mh-ssg/pull/15)
| Jun Song | [Blog Post](https://dev.to/juuuuuuun/testing-how-1d62) | [Github Actions Run](https://github.com/juuuuuuun/jun-ssg/actions/runs/1483349655) | [Testing PR](https://github.com/nguyenhung15913/OSD600-SSG/pull/21) |
| Tuan Phong Nguyen | [Blog Post](https://blog.andrewnt.dev/post/osd-600-lab-9) | [Github Actions Run](https://github.com/Andrewnt219/paper-csharp/actions/runs/1470219183) | [Testing PR](https://github.com/DukeManh/OSD_SSG/pull/17) |
| Joshua Li | https://dev.to/jli/adding-continuous-integration-2e8f | [Github Actions Run](https://github.com/joshuali7536/LennahSSG/actions/runs/1475085244) | [Testing PR](https://github.com/drew5494/the-great-site-generator/pull/14)
| Xiongye Jiang | https://dev.to/derekjxy/continuous-integration-1mcg | [Github Actions Run](https://github.com/DerekJxy/My-First-SSG/actions/runs/1478231984) | [Testing PR](https://github.com/ycechungAI/cmd-ssg/pull/50)
| Andre Willomitzer | [Blog](https://dev.to/andrewillomitzer/github-continuous-integration-basics-my-experience-2582)| [GitHub Actions](https://github.com/AndreWillomitzer/textToHTML_V2/actions/runs/1473325338) | [Testing PR](https://github.com/Kevan-Y/text-ssg/pull/30)
| Vivian Vu | [Blog Post](https://dev.to/vivianvu/osd600-adding-continuous-integration-ci-469h) | [Github Actions Run](https://github.com/hlavu/my-ssg/runs/4247846019?check_suite_focus=true) | [Testing PR](https://github.com/tuanthanh2067/cv-ssg/pull/34) |
| Suhhee Kim | [Blog](https://dev.to/suhhee1011/github-action-and-create-test-case-on-others-repo-32m6) |[GitHub Action](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/actions/workflows/node.js.yml)  | [PR- Add Test case](https://github.com/mkim219/kimchi-ssg/pull/31/files) |
| Le Minh Pham | [Lab 9 Blog Post](https://medium.com/@lmpham1/dps909-adding-continuous-integration-with-github-actions-b0b471b4edbc) | [Successful Github Actions Run](https://github.com/lmpham1/cool_ssg_generator/actions/runs/1482853245) | [Testing PR](https://github.com/irenejoeunpark/ssgApplication/pull/25) |
| Gus McCallum | [Blog Post](https://dev.to/gusmccallum/github-action-81m)| [Action Run](https://github.com/gusmccallum/GAS-ssg/actions/runs/1482360719)| [Testing PR](https://github.com/kiennguyenchi/potato-generator/pull/16) |
| Irene Park | [Blog Post](https://dev.to/irenejoeunpark/github-ci-integration-4de9) | [Github Actions Run](https://github.com/irenejoeunpark/ssgApplication/runs/4269864900?check_suite_focus=true) | [Testing PR](https://github.com/lmpham1/cool_ssg_generator/pull/26) |
| Gustavo Tavares | [Blog Post 😄 ](https://dev.to/gmotgit/osd600-lab-09-4ehi) | [Github Actions Run](https://github.com/GMOTGIT/GMOT-SSG/runs/4267926376?check_suite_focus=true) | [Testing PR](https://github.com/dhillonks/cli-ssg/pull/27) |
| Duc Bui manh | [Blognese](https://medium.com/@manhducdkcb/osd600-lab-9-continuous-integration-with-github-actions-52fcb23e8625) | [Github Actions](https://github.com/DukeManh/OSD_SSG/commit/4c45191327fd9b3b9f43bc85ee9eb014e575ca93) | [Testing PR](https://github.com/Andrewnt219/paper-csharp/pull/13) |
| Hung Nguyen | [Blog post](https://dev.to/nguyenhung15913/ci-test-for-osd600-ssg-2h3c) | [Action Run](https://github.com/nguyenhung15913/OSD600-SSG/actions) | [Testing PR](https://github.com/juuuuuuun/jun-ssg/pull/20) |
| Tue Nguyen | [Blog post](https://dev.to/tuenguyen2911_67/bugs-are-not-allowed-in-2613) | [GitHub Actions Run](https://github.com/TueNguyen2911/tue-1st-ssg/issues/28) | [Testing PR](https://github.com/GMOTGIT/GMOT-SSG/pull/22)  |
| Mizuho Okimoto | [Blog post](https://dev.to/okimotomizuho/add-continuous-integration-github-actions-workflow-2d9h) | [GitHub Actions Run](https://github.com/MizuhoOkimoto/pajama-ssg/pull/25) | [Testing PR](https://github.com/juuuuuuun/jun-ssg/pull/21) |
| Andrei Batomunkuev | https://medium.com/@andreibatomunkuev/ci-cd-github-actions-c0571a1358ba | [GitHub Actions Run](https://github.com/abatomunkuev/static_site_generator/actions) | [Testing PR](https://github.com/aserputov/QckStaticSiteGenerator/pull/18) |
|Qiwen Yu|[Blog](https://dev.to/qiwenyu/add-continuous-integration-to-github-repo-n54)|[Github Actions Run](https://github.com/Qiwen-Yu/TextHTMLPress/actions/runs/1483701730)|[Testing PR](https://github.com/lmpham1/cool_ssg_generator/pull/27)|
| Minh Quan Nguyen | [Blog Post](https://dev.to/mqnguyen/adding-continuous-integration-with-github-actions-33hm) | [ Successful GitHub Actions Run](https://github.com/mqnguyen5/mini-ssg/actions/runs/1474725084) | [Testing PR](https://github.com/TueNguyen2911/tue-1st-ssg/pull/30#event-5647003435) |
| Luigi Zaccagnini | [Blog Post](https://dev.to/luigizaccagnini/octo-continuous-integration-4kd) | [ Successful GitHub Actions Run](https://github.com/LuigiZaccagnini/octo/commit/e77e91278ca2305a9caaff5468fc0e6550b3a450) | [Testing PR](https://github.com/tpmai22/TS-SSG/pull/18) |
| Oliver Pham | [Blog Post](https://dev.to/oliverpham/how-i-set-up-github-actions-for-a-python-project-2b7o) | [Successful GitHub Actions Run](https://github.com/oliver-pham/silkie/actions/runs/1483843136) | [Testing PR](https://github.com/mqnguyen5/mini-ssg/pull/22) |
| Jiyun Jung | [Blog]() | [Successful GitHub Actions Run](https://github.com/jjung99/a1-ssg/commit/a7281b7b95a58a16200201d1a73a148a561ab85a) | [PR](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/pull/34) |
| Gerardo Enrique Arriaga Rendon | [Creating a CI pipeline for yassgy](https://dev.to/jerryhue/creating-a-ci-pipeline-for-yassgy-187h) | [Successful GitHub Actions Run](https://github.com/JerryHue/yassgy/actions/runs/1482901589) | [Testing PR](https://github.com/dbelokon/glazed-donut/pull/20) |
| Andrew Tassone | [Github Actions](https://dev.to/drew5494/learning-github-actions-the-great-site-generator-1mc6) | [Successful GitHub Actions Run](https://github.com/drew5494/the-great-site-generator/actions/workflows/learn-github-actions.yml) | [Testing PR](https://github.com/joshuali7536/LennahSSG/pull/25) |
| Alex Romanova | [Blog post](https://dev.to/sirinoks/mocking-fs-not-really-3jfa) | [GitHub Actions Run](https://github.com/sirinoks/SSGNode/actions/runs/1487197153) | [Testing PR](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/pull/35) |
| Francesco Menghi | [Blog post](https://dev.to/menghif/first-look-at-github-actions-41a0) | [Github Actions Run](https://github.com/menghif/dodo-SSG/pull/23) | [Testing PR](https://github.com/Reza9472/StaticSiteGenerator/pull/32) |
| Emily Phan | [Blog Post](https://dev.to/hphan9/set-up-git-hub-action-546c)  | [Github Actions Run](https://github.com/hphan9/shinny-ssg/actions) | [Pr](https://github.com/Qiwen-Yu/TextHTMLPress/pull/17)
| Francesco Menghi | [Blog post](https://dev.to/beamazedvariable/lab-10-ci-testing-and-contribute-test-to-other-ssg-project-2e5) | [Github Actions Run](https://github.com/tpmai22/TS-SSG/runs/4271742769?check_suite_focus=true) | [Testing PR](https://github.com/LuigiZaccagnini/octo/pull/20) |
| James Mai | [Blog](https://dev.to/beamazedvariable/lab-10-ci-testing-and-contribute-test-to-other-ssg-project-2e5) | [Github Actions](https://github.com/tpmai22/TS-SSG/runs/4271742769?check_suite_focus=true) | [Testing PR](https://github.com/LuigiZaccagnini/octo/pull/20) |