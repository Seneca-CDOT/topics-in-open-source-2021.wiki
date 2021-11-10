# Lab 7

## Due Date

Friday November 5 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of **Static Analysis** tooling.  Static analysis tools operate on our source code (static) vs. running program (dynamic).  They help us maintain the quality of our source code by fixing formatting issues, spotting suspicious coding constructs, or alerting us to common errors.  Most of us wouldn't write a document in a word processor without spellcheck, and neither should programmers write code without linters and other static analysis tools.  Using these tools is critical in a collaborative project with lots of contributors.  Programming is hard, and the best programmers know that they can't do it without good tools to help them.

**NOTE: Please watch [this week's video lecture](https://www.youtube.com/watch?v=KXdm4eQdc5s) before you start this lab.**

This lab will help you learn to work with and set up the following:

- an automatic source code formatter
- a source code linter
- command-line or project build scripts to run your static analysis tooling
- editor/IDE integration of your static analysis tooling
- write contributor documentation to setup and use your tools

For this lab you will are asked to work on your SSG project.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Create a Branch

Create a branch for your work.  All steps in this lab should be done on this branch, and you are encouraged to commit regularly (e.g., after you get each step working, commit).  When you are done, you'll be asked to squash all of your commits and merge to your default branch.

## Step 2: Create a CONTRIBUTING.md File

Create a new file, `CONTRIBUTING.md`, in the root of your project.  Move all sections of your `README.md` file that deal with setup and development to `CONTRIBUTING.md`.  When you are done the `README.md` file should discuss what your project is and how to **use* it, and `CONTRIBUTING.md` should discuss how to **develop** it.

We will be adding more details to `CONTRIBUTING.md` in the next steps.

Commit all the changes you've made to git.

## Step 3: Add a Source Code Formatter

Automatic source code formatters (also known as beautifiers or "pretty printers") take source code as input and produce properly formatted output.  Their goal is to establish a common format for all source code in the project.  

Pick a source code formatter for your SSG's language and add it to your repo.  Here are some suggestions, but you are free to use another that you want to try:

- JavaScript [Prettier](https://prettier.io/) or [Standard](https://standardjs.com/) 
- Java [Google Java Format](https://github.com/google/google-java-format) 
- Python [Black](https://pypi.org/project/black/) 
- C# [CodeFormatter](https://github.com/dotnet/codeformatter) or [Reshaper](https://www.jetbrains.com/resharper/) or [dotnet-format](https://github.com/dotnet/format)
- Go [gofmt](https://golang.org/cmd/gofmt/)
- Rust [rustfmt](https://rust-lang.github.io/rustfmt)
- C++ [clang-format](https://www.clangpowertools.com/blog/getting-started-with-clang-format-style-options.html)

After you've picked a formatter, do all of the following: 

- Read the docs for your formatter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Setup the formatter in your project.  This might mean adding files, packages, and settings.
- Often we configure settings for how the output should look (e.g., how to indent, where to put whitespace).  Choose any settings and add them to the formatter's configuration.
- Add any files or folders to be ignored.
- Create a simple "one-step" solution for running your formatter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language.
- Run the formatter via the command line on your entire project's source code and commit the changes.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the formatter until everything works again.
- Document how to use the formatter and "script" in `CONTRIBUTING.md` 

How much did the formatter change your code?  Were there are lot of indentation and formatting issues?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 4: Add a Linter

Linters help us spot "silly" mistakes that all programmers make, or help us avoid certain code patterns that often lead to bugs.  We want to make it easy for ourselves and new developers joining our project to not introduce bugs or bad code.  

Pick a linter for your SSG's language and add it to your repo.  Here are some suggestions, but you are free to use another that you find:

- JavaScript [ESLint](https://eslint.org) or [Standard](https://standardjs.com/) 
- Java [SpotBugs](https://spotbugs.github.io/) 
- Python [Flake8](https://flake8.pycqa.org/en/latest/index.html) or [PyLint](https://www.pylint.org/)
- C# [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers) 
- Go [golint](https://github.com/golang/lint) or [golangci-lint](https://golangci-lint.run)
- Rust [rust-clippy](https://github.com/rust-lang/rust-clippy#usage)
- C++ [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)

After you've picked a linter, do all of the following: 

- Read the docs for your linter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Setup the linter in your project.  This might mean adding files, packages, and settings.
- Often we configure various linting rules (e.g., what to check for and what to ignore).  Choose any settings and add them to the linter's configuration.
- Add any files or folders to ignore.
- Create a simple "one-step" solution for running your linter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language.
- Run the linter via the command line on your entire project's source code, fix the warnings and errors it finds, and repeat the process until there are no issues.  Once this is done, commit the changes.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the linter until everything works again.  It's usually possible to disable linters via special comments in your source code, but it's a better idea to fix the code so it doesn't have any issues.  Rewrite any code that the linter says is problematic.
- Document how to use the linter and "script" in `CONTRIBUTING.md` 

How many errors or warnings did the linter produce for your code?  How hard was it to fix them all?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 5: Editor/IDE Integration

Running static analysis tools at build time (i.e., using our scripts) is great because we can automate it.  However, it's also nice to provide a way to integrate them into our editor or IDE so that we get the benefits while we are writing code.  An automatic source code formatter can be run whenever we save the a file.  Similarly, we can have a linter running continuously and underlining errors or warnings as we type.  This lets us fix issues as soon as make them, and helps us produce better code.

We could set up our own personal editor to work the way we like, but then new contributors wouldn't have the same development environment as we do.  Instead, it's common to create configuration files and folders in our project that get read by the user's editor and and applied automatically.  For example, Visual Studio Code settings can be placed in a `.vscode/` folder.

Research how to integrate your Source Code Formatter and Linter into your editor.  I highly recommend using VSCode, but you can use which ever editor is most common to your language.  Add any necessary configuration folders and files to run your formatter when the user save's their code.  Also, integrate the linter so that warnings and errors are automatically shown.

Both steps will likely involve adding plugins or addons to your editor, and this may also be something that you can include in a configuration file.  

Once you have this working on your own computer, document how to get it working on a contributor's machine in `CONTRIBUTING.md`.  NOTE: prefer using automatic configuration files over manual instructions that people have to do.  The more you can automate this, the more likely it is that people will use it.

Commit all the changes you've made to git.

## Step 6: (Optional) Add a Git Pre-Commit Hook

If you're still up for a challenge, try to setup a git **pre-commit** hook to run your source code formatter on any changes that are being committed.  This will help developers not forget to run the formatter before they submit any changes or make a pull request.  The process for creating a git hook will be slightly different for each language or platform, so do some research.

## Step 7: Squash, Commit, Merge, Push

When you are done making code changes, rebase and squash your commits to a single commit.  Merge this with your `master` branch and push it to your `origin`.

Make note of the git commit URL for the work you did on this lab.

## Step 8: Write a Blog Post

When you have completed the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did the tools find in your code?  Did you have to fix a lot of issues?
- How did you get the tools to run from the command line?
- How did you integrate the tools with your editor/IDE?
- What did you learn from the process?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Git Commit URL                                                     |
|---------------|-------------------------|--------------------------------------------------------------------|
| Tuan Phong Nguyen | https://blog.andrewnt.dev/post/osd-600-lab-7 | [fd61344](https://github.com/Andrewnt219/paper-csharp/commit/fd61344a96c7d31f980486de184626434c90003d) | 
| Anatoliy Serputov | https://medium.com/@aserputov/how-to-follow-open-source-standards-42ffdb29b263| [523858b](https://github.com/aserputov/QckStaticSiteGenerator/commit/523858b9e6a229652a815973ddd5cba2895cdc28) | 
| Ahmad Rokay | https://dev.to/ar/formatting-and-linting-lab-7-5ff0 | [eb5a6f35](https://github.com/a-rokay/static-site-generator/commit/eb5a6f35d2877a0356a50287d40351f2429ea536) |
| Eugene Chung | https://ycechung-opensource.blogspot.com/2021/11/osd600-lab-7-static-analysis-tooling.html | [cc92dc8](https://github.com/ycechungAI/cmd-ssg/commit/cc92dc8498a3540fec6469373430197fb58ee567) |
| Tuan Thanh Tan | https://dev.to/tuanthanh2067/osd-600-lab-07-4dl8 | [6a068c](https://github.com/tuanthanh2067/cv-ssg/commit/6a068cf0cce994bd61668d82d0c415ae2807559e) |
| Diana Belokon | [blog](https://dev.to/belokond/stepping-into-static-analysis-tooling-b28) | [commit url](https://github.com/dbelokon/glazed-donut/commit/b1d157269731c34f12832b46f67c83dcf410386e) |
| Minsu Kim | https://dev.to/mkim219/formatter-linter-for-c-cb0 | [commit](https://github.com/mkim219/kimchi-ssg/commits/main) | 
| Andre Willomitzer | https://dev.to/andrewillomitzer/linting-oxyclean-for-your-code-5jg | [f9591ce](https://github.com/AndreWillomitzer/textToHTML_V2/commit/f9591ce0215c88c7da3b54bc34cc5cd704e937d4) |
| Minh Hang Nguyen | https://dev.to/minhhang107/adding-static-analysis-tools-to-ssg-5ao0 | [cb42061](https://github.com/minhhang107/mh-ssg/commit/cb420610496d510591b01dcc39be56dd564f714b) |
| Roxanne Lee | https://medium.com/@Roxanne.Lee/static-analysis-tooling-22e21a51d473 | [fcb00c2](https://github.com/rclee91/SiteGen/commit/fcb00c2) |
| Chi Kien Nguyen | https://dev.to/kiennguyenchi/c-static-analysis-tool-4f46 | [commit](https://github.com/kiennguyenchi/potato-generator/commit/b5f1015d6f10895d42fb25259d458e5d9312fa32) |
| Jun Song | https://dev.to/juuuuuuun/lab7-2mk9 | [commit](https://github.com/juuuuuuun/jun-ssg/commit/b532d8cfda1272b2f2924d5782534cedd4553f64) |
| Trang Nguyen | https://tracy016.medium.com/osd600-adding-static-analysis-toolings-b8488bf239da | [1dedd](https://github.com/trangntt-016/static-site-generator/commit/1dedd168b92169ec5017a14dbadeb6b2eda800e3) |
| Le Minh Pham | [Lab 7 Blog Post](https://medium.com/@lmpham1/dps909-adding-code-formatter-linter-to-my-python-ssg-ad9bba13d142) | [commit](https://github.com/lmpham1/cool_ssg_generator/commit/81484c3a642fe12ee0ff4c71215f8252a304772b) |
| Thanh Cong Van | https://dev.to/tcvan0707/osd600-lab-7-1pn9 |[dd325fd](https://github.com/tcvan0707/txt2html/commit/dd325fd3c04017da5c6c75afd08ea3c4b8432ad7)|
| Kunwarvir Dhillon | https://dev.to/dhillonks/adding-static-analysis-tooling-to-cli-ssg-16pd | [fb34290](https://github.com/dhillonks/cli-ssg/commit/fb34290b6496c750ecf556c8852c7a6025f9a85c) |
| Gustavo Tavares          | https://dev.to/gmotgit/osd600-lab-07-3pbj      | [8770a47](https://github.com/GMOTGIT/GMOT-SSG/commit/8770a47a838fd2952643154a851f473d028343aa)                                                    |
| Tue Nguyen | https://dev.to/tuenguyen2911_67/adding-more-tools-to-dev-environment-502e | [PR](https://github.com/TueNguyen2911/tue-1st-ssg/pulls?q=is%3Apr+is%3Aclosed) |
| Joshua Li | https://dev.to/jli/learning-how-to-use-static-analysis-tools-jie | [3107d05](https://github.com/joshuali7536/LennahSSG/commit/3107d0551b2279491dc0ccdea08f196c4708edf4) |
| Xiongye Jiang | https://dev.to/derekjxy/prettier-eslint-4ebj | [cdf3b06](https://github.com/DerekJxy/My-First-SSG/commit/cdf3b060b0cc11b72e485b8dd73584a52ae9a61f) |
| Irene Park | https://dev.to/irenejoeunpark/useful-tools-for-contribution-2ei0 | [5be3d6b](https://github.com/irenejoeunpark/ssgApplication/commit/5be3d6b654ab8c07448ec571b1802be4c84dd230) |
| Jia Hua Zou | https://medium.com/@jhzou/prettier-eslint-40eec86655f6 |[389263b ](https://github.com/JiaHua-Zou/Jia_SSG/commit/fffed19eff456e182d269e311f85b9edc9436579)
| Gus McCallum | [Blog](https://dev.to/gusmccallum/lint-lint-boom-5c3a) | [Commit](https://github.com/gusmccallum/GAS-ssg/commit/87128d1561e43fe7fb4b8cfb5f74522279603609) | 
| Kevan Yang | https://dev.to/pandanoxes/lab-7-add-contribution-guides-ec0 |[06c2779](https://github.com/Kevan-Y/text-ssg/commit/06c27793a6e732637253aed0af18f4ed1e005d43) |
| Japneet Singh Kalra | https://dev.to/japneetsingh035/how-to-improve-swift-code-using-swiftlint-2b8g | [86670d1](https://github.com/japneetsingh035/ModernSSG/commit/86670d10582c57dcab9b38cc39c3279e6fa37967)
| Luigi Zaccagnini | [Blog](https://dev.to/luigizaccagnini/using-static-analysis-tooling-with-open-source-67n) |[1d442bb forgot to squish](https://github.com/LuigiZaccagnini/octo/commit/1d442bbadf7dc78713e9c0b9a0d2f4361cd70ee6)
| Francesco Menghi | https://dev.to/menghif/formatter-linter-and-more-4gen | [f7cb851](https://github.com/menghif/dodo-SSG/commit/f7cb85121f27a25718252e0532b15e5667eab927) | 
| Alex Romanova | https://dev.to/sirinoks/linters-and-formatters-414m | [See 5 previous](https://github.com/sirinoks/SSGNode/commit/3ac024f9e3182e53baf9d845260751f2702a6129) |
| Roman Rezinkin| https://dev.to/romanrezinkin/dps909-lab-7-86l | [Commit Link](https://github.com/roman-rezinkin/RomanStaticSG/commit/854155cdba236054209c23df57c08c61ef1ae4ff) |
|Tengzhen Zhao | https://dev.to/yodacanada/lab-7-use-static-analysis-tooling-to-manage-project-epk | [d7cb1f4](https://github.com/Yoda-Canada/Magic-SSG/pull/18/commits/d7cb1f440715d7acab068ecc4b917713c00129d9) |
| Mizuho Okimoto | [Use Static Analysis tools to my Static Site Generator](https://dev.to/okimotomizuho/use-static-analysis-tools-to-my-static-site-generator-7bj) | [317594d](https://github.com/MizuhoOkimoto/pajama-ssg/commit/317594df6feff71ff93cfd8f9bd7f37f43784ab6)
| Minh Quan Nguyen | https://dev.to/mqnguyen/static-analysis-tooling-n55 | [ba22d2d](https://github.com/mqnguyen5/mini-ssg/commit/ba22d2d30f7457593d57bca13b4c5f8ea933e216) |
| Leyang Yu | https://dev.to/lyu4321/formatting-and-linting-for-js-dd0 | [98bed47](https://github.com/lyu4321/jellybean/commit/98bed4748bc34ab5905659d45d31df9d7ff496af) | 
| Vivian Vu | https://dev.to/vivianvu/osd600-adding-static-analysis-tools-46bh | [8dfbe63b](https://github.com/hlavu/my-ssg/commit/8dfbe63b9a9478f4608c141b5367a442054cc7b6) | 
| Oliver Pham | https://dev.to/oliverpham/2-static-analysis-tools-to-enhance-your-productivity-3d5b | [6466495](https://github.com/oliver-pham/silkie/commit/64664957152aec5eca4aded8949a5464f02ef4fa) |
| Reza Poursafa | https://medium.com/@rezapscodes/add-static-analysis-tooling-to-static-site-generator-project-f7c1e2db5153 | [eaa9e80](https://github.com/Reza9472/StaticSiteGenerator/commit/eaa9e80fe28ced13e9c53902ab7a10780ff9f1ed)
| Amasia Nalbandian | [Setting up the guidelines](https://dev.to/amasianalbandian/setting-up-the-guidelines-47aa) | [11eb032](https://github.com/AmasiaNalbandian/static-site-generator/commit/11eb032cd1e982e493b4b18c518b38e2d480df81)
| Andrew Tassone | [Adding a Linter](https://dev.to/drew5494/adding-a-linter-the-great-site-generator-1ph3) | [8b3ebf4](https://github.com/drew5494/the-great-site-generator/commit/d2ce6eea082830dfacaf10f3ed9008b91d64937a) |
| Hung Nguyen | https://dev.to/nguyenhung15913/formatting-and-linting-in-osdssg-269k | [91c40cf](https://github.com/nguyenhung15913/OSD600-SSG/commit/91c40cf9dbf5b650ecbe1419296cf7192de9bf9e) |
| Gerardo Enrique Arriaga Rendon | [Setting up rustfmt and clippy for yassgy](https://dev.to/jerryhue/setting-up-rustfmt-and-clippy-1ome) | [32b3783](https://github.com/JerryHue/yassgy/commit/32b37838ec3bf79cf71cf94ecc5d1462eb5e3d76) |
|Emily Phan| [Blog](https://dev.to/hphan9/prettier-your-c-code-with-dotnet-format-75) | [commit](https://github.com/hphan9/shinny-ssg/commit/19283c2c485f5b45489150d8a7304b10dfd709ea)
| Duc Bui Manh | [blog](https://medium.com/@manhducdkcb/osd600-lab-7-javascript-static-analysis-tooling-101134b61a0c) | [cf030e1d](https://github.com/DukeManh/OSD_SSG/commit/cf030e1daca7e0b632a6de01b046e4b8ea4d79ca) |
| Andrei Batomunkuev | https://medium.com/@andreibatomunkuev/exploring-static-analysis-tools-e05536afd49 | [16838b85](https://github.com/abatomunkuev/static_site_generator/commit/16838b85704ddca1f7e901f23ed465ec698720f3) |
| Jiyun Jung | https://dev.to/jjung99/applying-code-formatter-to-my-ssg-51ce | https://github.com/jjung99/a1-ssg/commit/e9ec6a85e4c664850942d60999ce87b1ebd012cc |
|Qiwen Yu|[Blog](https://dev.to/qiwenyu/project-management-static-analysis-tools-6kf)|[d6119cb](https://github.com/Qiwen-Yu/TextHTMLPress/commit/d6119cb342b6895a8d522e9451c36488345c2e12)|
| Suhhee Kim | [Add prettier and eslint](https://dev.to/suhhee1011/add-prettier-and-eslint-3hk) | [5fcde0](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/5fcde04adce33a1163564619de3c463f3dbccba4) |
| James Mai | [blog](https://dev.to/beamazedvariable/lab-7-the-lab-i-have-been-asking-for--3gpg) | [46d9429](https://github.com/BeAmazedVariable/TS-SSG/commit/46d94293053fcab630e0fabad4676e9ad3adb540) |
| Antonio Bennett | [blog](https://dev.to/antoniobennett/making-it-easier-to-contribute-to-open-source-215o) | [dab3db59](https://github.com/Antonio-Bennett/rssg/commit/dab3db59) |