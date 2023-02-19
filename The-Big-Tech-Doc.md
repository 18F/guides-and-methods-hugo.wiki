Table of contents:
* Background and Goals
* Why Hugo?
* Getting access
* ADRs
* Checking Performance
* Best practices
* Prototypes demonstrated (loose, performance test, new IA)
* Creating new pages
* Creating new sections
* How the navigation works
* Running accessibility checks
* Roadmap to production
* CMS Research

## Background and Goals
This document is for engineers new to the Guides and Methods Team. It also benefits anyone that wants to learn about [Hugo](https://gohugo.io/) as a static site generator, why it’s a good option for our partners, and best practices for building software for content editors.

If you prefer to just get started and explore on your own, follow the repository [README](https://github.com/18F/guides-and-methods-hugo/blob/main/README.md#18f-guides-and-methods-hugo-prototype) for local development instructions.
At the time of this writing, there are 10 guides in 10 separate repositories. The Guides and Methods team created a prototype to demonstrate how to centralize the guides into [one repository](https://github.com/18F/guides-and-methods-hugo) while improving performance and maintenance.

Following the 18F model, we used this opportunity to address the content across the guides. This prototype demonstrates how a new, centralized information architecture could be implemented.

We had a lot of technical hypotheses, which this prototype can continue to test:
[Airtable](https://airtable.com/app6Ftwww4doq3IRV/tblfIncQxoyDUDv3L/viwqXfcV1b8bk5h3H?blocks=hide) of hypotheses with the Technical label. 
[Full list](https://docs.google.com/document/d/1oreCEEB1gXBMJuUi751ow_--tRHXq_6raqv3qlSGOdY/edit?usp=share_link) of architectural hypotheses.
For a list of the existing Guides and their GitHub repositories, see the [18F guides index](https://docs.google.com/spreadsheets/u/0/d/1qANYlQOgwwjuut4OofNE761Z6SKKYC8TJyYrwD5P6hU/edit) (18F Only 🔒)

## Why Hugo?
The Guides and Methods team needed a JAMstack git-based framework that can run on cloud.gov Pages to replace Jekyll. It has to be easy to learn, fast for prototyping, easy for vendor developers to pick up and manage in sandboxes and in production. We identified common developer tasks and examined how quickly and easily different frameworks allowed us to implement them. Hugo stood out by having excellent documentation and many pre-built (out-of-the-box) functions to perform these tasks. See [Benefits](#).

A collection of Technical Requirements for the Guides & Methods: [Technical Requirements](https://docs.google.com/document/u/0/d/1rIQa1qG1FgXIUJ8y9QBpSOnjYJO6F_gxjOFFiEDm6AI/edit)

A presentation on the decision process: [Engineering Huddle - Replacing Jekyll for our Guides & MethodsEngineering Huddle - Replacing Jekyll for our Guides & Methods](https://docs.google.com/presentation/u/0/d/1Adqp63pKuT_qHhkIqMtHqDNKDiLodfL0tFEk76RY-0I/edit)

## Benefits

**You don’t have to know Go.** Although Hugo is written in the [Go](https://golang.org/) programming language to support multiple platforms, you don’t have to be a Go developer. You don’t even have to install Go. Just grab a precompiled binary from [Hugo’s Releases](https://github.com/gohugoio/hugo/releases) page. [Explain how this works on Pages]

**Git-based.** Independent of Git version control provider (GitHub, which is low FISMA, GitLab which is moderate FISMA)

**Easy to follow documentation.** I installed Go locally on a Mac with [Homebrew](https://gohugo.com.cn/getting-started/installing/#homebrew-macos), following Hugo’s Getting Started guide. Within minutes I had a working local site. It took me __ days from initially poking around the documentation to having a fully fledged prototype. See snapshots of my progress in the [GitHub repository](https://github.com/18F/guides-and-methods-hugo/commits/main).

**Standardized functions** to create new content using [archetypes](https://gohugo.io/content-management/archetypes/). 
Archetypes are content template files in the archetypes directory that contain preconfigured front matter and even content disposition for the Guides and Methods content types. These are used when you run the `hugo new` command. See how we implemented archetypes in [Creating new pages](https://docs.google.com/document/d/1FZLIN7kgF69Mp_cpr2aEz1wsE2YtphJbPw9G2UJLU04/edit#heading=h.1knkjpbo6gm1) and [Creating new sections](https://docs.google.com/document/d/1FZLIN7kgF69Mp_cpr2aEz1wsE2YtphJbPw9G2UJLU04/edit#heading=h.hmmhdl4evyt6). 
Having archetypes allows us to potentially connect these functions to  content management system actions.

**Live reload by default** allows us to make the changes to the site configuration, (or any other file in the Guides and Methods site) while the Hugo server is running, and instantly see changes in the browser.
This means we don’t have to stop/start the server to pick up config changes. You’ll see the log message `Change of config file detected, rebuilding site`. 
You might have to hard reload your browser cache once in a while.

**Git submodule support.** Use these to add [themes](https://themes.gohugo.io/) without worrying about maintaining them. Updating the theme is as simple as running a git command, instead of manually updating files.

**Template partials** can be used for USWDS components. This allows us to update USWDS HTML separately.

**Simple multi language support.** Jekyll notoriously made multi language support hard and had no out of the box options. Various plugins had to be installed and not all of them were maintained. Hugo offers not only makes setting up multi language easy on Guides and Methods, it handles URL permalinks and redirects flawlessly and has options to spin up servers per language. Since all URLs are generated from the root, the English home page .Permalink is set to https://example.com/, not [https://example.com/en](https://example.com/). If a file has no language code, it will be assigned the default language of English.

**Page resource handling** allows images, pdfs, and other documents, can have page-relative URLs and their own metadata.
Page resources are only accessible from page bundles, the directories with index.md or _index.md files at their root. Page resources are only available to the page with which they are bundled.
You can create [page bundle archetypes](https://gohugo.io/content-management/archetypes/#directory-based-archetypes), which is a superb feature! It allows us to create entire sections with default content just by running a script. Imagine adding an entirely new guide with preloaded content, pages, and navigation just by running a one-line script. Not only is this a time saver for engineers, but this script can be tied to a content management system action. Potentially, a product owner could start a new guide with no engineering work. Read about [Creating new sections](https://docs.google.com/document/d/1FZLIN7kgF69Mp_cpr2aEz1wsE2YtphJbPw9G2UJLU04/edit#heading=h.hmmhdl4evyt6) to learn how we implemented this.

**Dynamic menus.** Hugo makes no assumptions about how your rendered HTML will be structured. Instead, it provides all of the functions you will need to be able to build your menu however you want.

**Section page templates** are a HUGE asset. They allow us to create custom  layouts for a specific section. Just by giving the custom layout the same name as a section, Hugo automatically recognizes it and will apply the customized template layouts instead of the parent theme layouts. This is a powerful tool to create a section that has a different “look and feel” but maintains the same infrastructure behind the scenes. See the [“fancy theme”](https://docs.google.com/document/d/1FZLIN7kgF69Mp_cpr2aEz1wsE2YtphJbPw9G2UJLU04/edit#heading=h.q9pw52ehzaib) description to see how we implemented this. 

**Blocks** allow you to override parts of the base template (for example, a footer) in other templates. This feature makes templates more powerful and layouts more modular. 
[
**Goldmark](https://github.com/yuin/goldmark/) **is the default Markdown parser as of Hugo 0.60. Hugo creator Bjørn Erik Pedersen (also known as [@bep](https://github.com/bep)) [says](https://github.com/gohugoio/hugo/blob/master/docs/content/en/getting-started/configuration-markup.md#goldmark) it’s “fast, it’s CommonMark compliant and it’s very flexible.”

**Cached partials** for header and footer [Partial Templates | Hugo](https://gohugo.io/templates/partials/#cached-partials) 

**Google Analytics.** Provide your tracking ID in your configuration file. Also [Internal Templates | Hugo](https://gohugo.io/templates/internal#configure-google-analytics) 

**Fingerprinting** for any asset. The default hash function is sha256. Other available functions are sha384 (from Hugo 0.55), sha512 and md5. 

**Other cool benefits**

* Image minification and resizing
* Simple sitemap generation