# Lab 6

## Due Date

Friday October 29 by Midnight.

NOTE: you have an extra week to complete this lab, which is also longer than previous labs. Please don't leave it until the last minute.  Start it now and iterate on it over the next few weeks.

## Overview

Over the next two weeks, we are going to extend our SSG projects by exploring the features of a popular SSG, [Docusaurus](https://docusaurus.io/).  We'll also use this lab in order to learn how Docusaurus works. Seneca is in the process of converting all of our C/C++ curriculum to an [OER](https://en.wikipedia.org/wiki/Open_educational_resources) version based on Docusaurus, and in the second half of the course, you'll have a chance to contribute to this project.

[Docusaurus](https://docusaurus.io/) is a React-based static site generator [built and maintained by Facebook](https://github.com/facebook/docusaurus).  It helps projects document their technology for users and developers, without having to put a lot of effort into creating a full website. Lots of projects use Docusaurus for their project documentation, for example [Jest](https://jestjs.io/), [Redis](https://developer.redis.com/), [creact-react-app](https://create-react-app.dev/), [Home Assistant](https://developers.home-assistant.io/), [React Native](https://reactnative.dev/), and [many more](https://docusaurus.io/showcase).

This lab will help you practice the following:

- setting up and learning the Docusaurus project for a documentation site
- evaluating existing open source projects for inspiration and ideas when building your own solutions
- prototyping a new feature in your SSG
- estimating and planning a change to your software
- implementing a working proof-of-concept quickly
- planning future work via Issues

## Step 1: Learning Docusaurus

Please read the [Docusaurus Docs](https://docusaurus.io/docs) and [Installation instructions](https://docusaurus.io/docs/installation). Create a new Docusaurus website and repo and publish your sample site. NOTE: you don't need to any documentation, just learn how the tool works, get it working and hosted on your site's GitHub Pages.

When you're done, you should have two URLs:

1. A new GitHub Repo: https://github.com/{your-username}/{your-docusaurus-sample-repo}
1. A new GitHub Pages hosted Site: https://{your-username}.github.io/{your-docusaurus-sample-repo}

# Step 2: Copy a Cool Feature from Docusaurus 

Docusaurus is full of cool and interesting features. In the open source world, it's fine to copy where licenses allow it. [Docusaurus' License](https://github.com/facebook/docusaurus/blob/main/LICENSE) allows you to "use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software," as long as you accept the license.

You are asked to pick a feature of Docusaurus that you think is interesting. You are free to pick whatever feature you like based on Docusaurus, but here are some suggestions:

- Search Engine Optimization (SEO), including `meta` tags in the HTML head
- Improved Accessibility of generated HTML
- Support for React components
- [Themes](https://docusaurus.io/docs/using-themes)
- [Plugins](https://docusaurus.io/docs/using-plugins)
- Configurable [Sidebar](https://docusaurus.io/docs/sidebar) (i.e., table of contents)
- Full Markdown support (e.g., swap out your basic version for an open source library/module that does it fully)
- Syntax Highlighting for code blocks
- Search
- [Static Assets](https://docusaurus.io/docs/static-assets#referencing-your-static-asset) for images, stylesheets, etc.
- [Markdown Frontmatter](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-content-docs#markdown-frontmatter) support
- Blog posts in addition to Pages

# Step 3: Plan your Feature and File Issues

Plan out how you'll implement a prototype of this feature using GitHub Issues.  File Issues in your SSG repo to document what needs to be done and ideas on how you'll approach the work.  The smaller you can make each Issue, the easier it will be to fix them.

Next, prototype the feature in your SSG project.  Prototyping means building just enough of a feature in order to understand how the finished version might work.  It doesn't need to be 100% complete or perfect.  With a prototype, going fast is more important than being meticulous and detail oriented.

Create a branch and start implementing your code, committing to git as you knock off various bits of the work.

When you're done, you should have something that can be squashed and merged into your default branch.  It can be a simple proof-of-concept (missing key elements), as long as it works and proves your idea.

# Step 4: File Follow-Up Issues

The chances of you being able to write the entire feature in the time you have are slim.  By the end of the two weeks, for any aspects of the feature that you can't get done, file more Issues to be fixed later on.  Challenge yourself to stay on schedule, and convert unfinished work into Issues to be solved in subsequent releases.  Figure out what you need to cut in order to ship something on time.  Shipping on time is more important than being perfect and never shipping. Software is never done, so it's important to learn to embrace the chaos of rolling releases and ongoing bug fixes. 

# Step 5: Write a Blog Post

After you're all done, write about the experience.  Here are some ideas to touch on in your post:

- How would you describe Docusaurus to a friend who has never used it before?
- What was it like to set up a Docusaurus project?
- Which feature did you decide to copy from Docusaurus?  Why did you choose it?
- How did you approach adding it to your SSG?
- How did the planning experience compare to the actual work?  How close were you in your estimation about what you could get done vs. what was left for the future?
- Talk about your prototype of the feature: what does it do?
- What are your next steps for the feature and how can people get involved to help you move it forward (e.g., issues you've filed)

Remember, make sure you include URLs to everything you discuss.

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name   | Blog Post (URL)  | Docusaurus Demo Site URL | Squashed Commit of New Feature |
|--------|------------------|--------------------------|---------------------|
|Name    | https://example.com/blog/1 | https://username.github.io/docusaurus-sample | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca) |
|Anatoliy Serputov  | https://medium.com/@aserputov/docusaurus-build-optimized-websites-quickly-75fee49f8e43 |   https://aserputov.github.io/docu/ | [e215f95](https://github.com/aserputov/QckStaticSiteGenerator/commit/e215f95d757c26b0eef2769436f206e8f104b5d2) |
|Trang Nguyen  | https://tracy016.medium.com/osd600-cloning-a-docusauruss-feature-2330e552f16d |   https://trangntt-016.github.io/docusaurus-sample/ | [834eea](https://github.com/trangntt-016/static-site-generator/commit/834eea9d2ee3b289a2f793d27a0603072b7c8b20) |
|Tuan Phong Nguyen | https://blog.andrewnt.dev/post/osd-600-lab-6 |  https://andrewnt219.github.io/my-website/ | [99ad7302](https://github.com/Andrewnt219/paper-csharp/commit/99ad73026c60f23cd566f45f1ecdd5befbf398e0) |
|Minsu Kim |[https://dev.to/mkim219/mimicking-features-from-docusaurus-10o1](https://dev.to/mkim219/mimicking-features-from-docusaurus-10o1) |[https://mkim219.github.io/docusaurus-sample/](https://mkim219.github.io/docusaurus-sample/)|[98e689b](https://github.com/mkim219/kimchi-ssg/commit/98e689b8bc66de7ba545982d121fa57f58893a50)<br /> [89cc6d5](https://github.com/mkim219/kimchi-ssg/commit/89cc6d5aea1a67af8e6856c25cf54d1a408e7ea5)<br /> [98cb9ec](https://github.com/mkim219/kimchi-ssg/commit/98cb9ec0d932df6515a407a368784fbc68d379bc)|
|Eugene Chung | [https://ycechung-opensource.blogspot.com/2021/10/lab-6-working-with-docusauraus.html](https://ycechung-opensource.blogspot.com/2021/10/lab-6-working-with-docusauraus.html) | https://ycechungai.github.io/cmd-ssg-docs/docs/intro | [6536f0a](https://github.com/ycechungAI/cmd-ssg/commit/6536f0aeb46becb52bdccd66865036b5302f8d54)|
| Chi Kien Nguyen | https://dev.to/kiennguyenchi/implement-a-docusaurus-feature-35oe | https://kiennguyenchi.github.io/knc-docusaurus-website/index.html | [commit](https://github.com/kiennguyenchi/potato-generator/commit/bdc9ca305d581675a9c972e86863e96b7a4596fb) |
| Tengzhen Zhao | https://dev.to/yodacanada/lab-6-apply-a-cool-feature-from-docusaurus-to-my-ssg-p25 | https://yoda-canada.github.io/tengzhen-docusaurus-sample/ | [aaae462](https://github.com/Yoda-Canada/Magic-SSG/pull/15/commits/aaae462690a133fbc761f854594b0a408910d8a5) |
| Kunwarvir Dhillon | https://dev.to/dhillonks/exploring-docusaurus-and-enhancing-cli-ssg-1cn6 | https://dhillonks.github.io/docusaurus-sample/ | [eb670a37](https://github.com/dhillonks/cli-ssg/commit/eb670a37b618bf784a16b2bcf52374ec62dc043b) |
| Roman Rezinkin | https://dev.to/romanrezinkin/dps909-lab-6-3j4c | https://roman-rezinkin.github.io/DPS909_Docusaurus/ | [109fe39](https://github.com/roman-rezinkin/RomanStaticSG/commit/109fe39e5e604c22fddb12044cfe4fc04bc9efa4) |
|Gustavo Tavares  | https://dev.to/gmotgit/osd600-lab-06-4c9i| https://osd-600-lab-06-site.vercel.app/ | [37d7bfd9](https://github.com/GMOTGIT/GMOT-SSG/commit/37d7bfd9f9393e6b57d30a52d32bb9bc497e38e6) |
|Emily Phan | [blog](https://dev.to/hphan9/docusaurus-1a4h) | https://hphan9.github.io/emilyPage/ | [issue](https://github.com/hphan9/shinny-ssg/issues/18)
|Minh Hang Nguyen | https://dev.to/minhhang107/static-site-generator-support-static-files-f73| https://minhhang107.github.io/sample-docusaurus | [4ffc2e9](https://github.com/minhhang107/mh-ssg/commit/4ffc2e934d1266eecd8f349cd652c3632afb0b68) |
| Japneet Singh Kalra | https://dev.to/japneetsingh035/adding-more-features-to-ssg-similar-to-docusaurus-26pi | https://japneetsingh035.github.io/docusaurus/ | [418540a](https://github.com/japneetsingh035/ModernSSG/commit/418540ab667144281e1c9b30207acf2d9a6814a0) |
| Le Minh Pham | [Blog Post](https://medium.com/@lmpham1/dps909-customize-your-own-sidebar-with-this-new-feature-of-cool-ssg-generator-a4a84140c525) | [Hosted Docusaurus Site](https://lmpham1.github.io/docusaurus-hello-world/) | [0f719ac](https://github.com/lmpham1/cool_ssg_generator/commit/0f719ac0b4df0aed8e0a1c404ff5109f1b9d20e7) |
| Thanh Cong Van | https://dev.to/tcvan0707/osd600-lab-6-docusaurus-2nae | https://tcvan0707.github.io/my-website/ | [eabfc5f](https://github.com/tcvan0707/txt2html/commit/eabfc5fd537e2d2ce9d34a429d0f138a96acd08c) |
| Hung Nguyen | https://dev.to/nguyenhung15913/osd600-ssg-with-docusaurus-features-3m31 | https://nguyenhung15913.github.io/osddocusaurus/ | [39cb70e6](https://github.com/nguyenhung15913/OSD600-SSG/commit/39cb70e6d036132a14e735410dc91b8d185aa1d1)
| Ahmad Rokay | https://dev.to/ar/trying-out-docusaurus-lab-6-2gae | https://a-rokay.github.io/docusaurus-test/ | [9c9c5ffb](https://github.com/a-rokay/static-site-generator/pull/17/commits/9c9c5ffb065efd9558ba1b6b6c243412afc1afc9)
| Andre Willomitzer | https://dev.to/andrewillomitzer/docusaurus-adventures-and-ssg-inspiration-4op6 | https://andrewillomitzer.github.io/andrewillomitzerDocusaur/ | [2aef898](https://github.com/AndreWillomitzer/textToHTML_V2/commit/2aef898cc28d951c779e47e3b13832d3fad990c9#diff-936abe23603122a101996b9b28ce952b6f455204bfc34cae4fff7d4f8d55d6e0) |
| Oliver Pham | https://dev.to/oliverpham/prototype-markdown-frontmatter-support-for-silkie-502a | https://oliver-pham.github.io/docusaurus-demo/ | [68f8cc8](https://github.com/oliver-pham/silkie/commit/68f8cc85f3c6be9023bc4c666524c1f7b38243e5) |
| Joshua Li | https://dev.to/jli/checking-out-docusaurus-9dg | https://joshuali7536.github.io/DocusaurusSampleSite/ | [5937652](https://github.com/joshuali7536/LennahSSG/commit/5937652d561d488117877e0e9d8d37c41b9acb5b), [e9a05c0](https://github.com/joshuali7536/LennahSSG/commit/e9a05c09b3f0399a3dbb441cc7612dedebff2423) |
| Leyang Yu | https://dev.to/lyu4321/adding-markdown-support-to-a-static-site-generator-1f86 | https://lyu4321.github.io/docusaurus-website/ | [aaf53ca](https://github.com/lyu4321/jellybean/commit/aaf53cabf16655f26f019737b67d377323768a48) |
| Francesco Menghi | https://dev.to/menghif/checking-out-docusaurus-2nd5 | https://menghif.github.io/my-docusaurus-website | [b5ca26f](https://github.com/menghif/dodo-SSG/commit/b5ca26f23aa36605d6b6f8c032d92e76cb6aa21e), [fb89f41](https://github.com/menghif/dodo-SSG/commit/fb89f413fab9413e101329cad24192ad83df751f) |
| Minh Quan Nguyen | https://dev.to/mqnguyen/prototype-markdown-and-static-assets-support-for-ssg-547e | https://mqnguyen5.github.io/docusaurus-demo/ | [9741451](https://github.com/mqnguyen5/mini-ssg/commit/9741451725e997c504976c2a0c37e36b50e69a00) |
| Tuan Thanh Tan | https://dev.to/tuanthanh2067/implement-cool-features-for-my-static-site-generator-6k2 | https://tuanthanh2067.github.io/docusaurus-sample-repo/build/index.html | [d1e0f28](https://github.com/tuanthanh2067/cv-ssg/commit/d1e0f28c17e66f02fa564bf6538a48a5157aa4ed) |
| Antonio Bennett | [Blog](https://dev.to/antoniobennett/meta-programming-56j3) | [Docusaurus Demo](https://antonio-bennett.github.io/docusaurus-demo/) | [fb117cf4](https://github.com/Antonio-Bennett/rssg/commit/fb117cf4) |
|Gus McCallum | [Blog](https://dev.to/gusmccallum/lab-6-1e40) | | [Commit](https://github.com/gusmccallum/GAS-ssg/commit/4311327116a319d3c4cc6781010c2bc2a930ab89) |
| Reza Poursafa | https://medium.com/@rezapscodes/osd600-using-docusaurus-for-documentation-be69ce9a63a2 | https://reza9472.github.io/Docusaurus/ | [3e26a86](https://github.com/Reza9472/StaticSiteGenerator/pull/25/commits/3e26a8606e6fbac706962de64331a7cc1c02df45)
| Vivian Vu | https://dev.to/vivianvu/osd600-adding-new-feature-from-docusaurus-1k7l | https://hlavu.github.io/Docusaurus-Sample/ | [fbdf8e4](https://github.com/hlavu/my-ssg/commit/fbdf8e4866787c48425fab5a1303c25004f286ae)|
| Mizuho Okimoto | [Open Source: Copy a Cool Feature from Docusaurus](https://dev.to/okimotomizuho/open-source-copy-a-cool-feature-from-docusaurus-f74) | https://mizuhookimoto.github.io/Docusaurus_sample | [a4433b4](https://github.com/MizuhoOkimoto/pajama-ssg/commit/a4433b494c3b14738b800a551d504bc6c80016a7)|
|Amasia Nalbandian| [looking for the right one](https://dev.to/amasianalbandian/looking-for-the-right-one-3b1k) | [Github Page](https://github.com/AmasiaNalbandian/docusaurus-site/deployments/activity_log?environment=github-pages) | [bd7dc30](https://github.com/AmasiaNalbandian/static-site-generator/commit/bd7dc30c12b19360b6f140a2962c6fc946fb45b4) |
|Roxanne Lee | https://medium.com/@Roxanne.Lee/lab-6-docusaurus-2e1d31e15c83 | [Sample Site](https://rclee91.github.io/sampleDocu/) |[3384cee](https://github.com/rclee91/SiteGen/commit/3384cee) | 
|Ritik Bheda| https://dev.to/ritikbheda/adding-docusaurus-site-4gih | [GitHub Page](https://ritikbheda.github.io/docusaurus) |[commit](https://github.com/ritikbheda/commandline-ssg/commit/d8e515d2c551c8fedd247e2f47e49c6209516a63) | 
|Jun Song| https://dev.to/juuuuuuun/about-lab6-2c2k | [First GitHub Page](https://juuuuuuun.github.io/Dinosaurs-are-cool/) |[commit](https://github.com/juuuuuuun/jun-ssg/commit/0ea09160fa14414f04ca188bdea4b914a90d90be) | 
|Andrei Batomunkuev| https://medium.com/@andreibatomunkuev/implementing-features-from-docusaurus-b76e5515f984 | [Docusaurus Example](https://abatomunkuev.github.io/docusaurus_OSD600/) | [Squashed commit](https://github.com/abatomunkuev/static_site_generator/commit/2e40e9b2d4a04d3dc5637161ffdc96a4e78abcb9) |
|Suhhee Kim| https://dev.to/suhhee1011/using-docusaurus-16ak | https://suhhee1011.github.io/docusaurous/ | [1d161b0](https://github.com/suhhee1011/suhheeKim_OSD_release0.1_create_ssg/commit/1d161b0f1476df72a4414bd7e54c542938a16421) |
| Tue Nguyen | [Blog](https://dev.to/tuenguyen2911_67/inspired-by-docusaurus-2cm6) | [Docusaurus demo](https://dev.to/tuenguyen2911_67/inspired-by-docusaurus-2cm6) | [1a3ba2dd](https://github.com/TueNguyen2911/tue-1st-ssg/commit/1a3ba2dd941eb5ebabd48ffcb30c0e9a7aad3408) |
| Kevan Yang | [Blog](https://dev.to/pandanoxes/lab-6-adding-docusaurus-features-39e6) | [Docusaurus demo](https://kevan-y.github.io/text-ssg-docs) | [8539d5d7](https://github.com/Kevan-Y/text-ssg/commit/8539d5d7e4fe29d1cf68a9b1fbaa5676d3753b41) |
| James Mai | [Blog](https://dev.to/beamazedvariable/lab-6-experience-a-mature-ssg-project-hb9) | [Docusaurus demo](https://beamazedvariable.github.io/docusaurus_testing/) | [051a53](https://github.com/BeAmazedVariable/TS-SSG/commit/051a53ccf4a35ee47a03760cc0fb406bcce5bdf9) |
| Jia Hua Zou | https://medium.com/@jhzou/inspired-by-docusaurus-1ee44a9ef823 | https://jiahua-zou.github.io/JiaHua-Zou-docusaurus-demo/ | [72af92a](https://github.com/JiaHua-Zou/Jia_SSG/commit/8712f47824bfb41491e269d4ed49cdd0c68a2e1b) |
| Luigi Zaccagnini | https://dev.to/luigizaccagnini/inspired-to-improve-octo-4gmj | https://luigizaccagnini.github.io/docusaurus-demo/ | [1aa2423](https://github.com/LuigiZaccagnini/octo/commit/1aa2423ed0a119141a0901871fb2e94e3a8b63dd) |
| Jiyun Jung | https://dev.to/jjung99/getting-to-know-about-docusaurus-3nda | https://jyssg-docusaurus.netlify.app/ | [e46a0a0](https://github.com/jjung99/a1-ssg/commit/e46a0a08b6fdb24b82ccb632cb6482c68e650bb9) |
|Qiwen Yu|[blog](https://dev.to/qiwenyu/lab-6-learn-from-docusaurus-for-my-ssg-texthtmlpress-15ie)|https://qiwen-yu.github.io/docusarus-example/|[9a3b38e](https://github.com/Qiwen-Yu/TextHTMLPress/commit/9a3b38e8964426c1da4149767cd4e41c56853828)|
|Duc Bui Manh|[blog](https://medium.com/@manhducdkcb/osd600-lab-6-ef1dec100f7f)|https://dukemanh.github.io/award-winning-doc/|[f4c8a40](https://github.com/DukeManh/OSD_SSG/commit/f4c8a40238e960c9441c26394cc33cf402118d29)|