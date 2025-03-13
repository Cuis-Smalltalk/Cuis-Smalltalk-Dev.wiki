# A self-help guide to look for particular information about anything related to Cuis Smalltalk in a more or less systematic fashion

_Nota bene: I am writing this guide for [myself](https://github/stormwatch), but I believe it will also help others. The main goal is for us, cuisers, to be able to find information faster, and relieve us from the burden of repeating ourselves. A secondary goal is to amend, remove or emphasise discrepancies, inaccuracies and redundancy._

_The order in which resources appear matter, and is based on what I'd do if I remembered every one of them. If you believe that anyone is misplaced just move it to wherever you think fits best, but please add a note in the “edit message” dialog box, below._

_I am writing in the wiki in the hope that this document can be improved by others, and maybe at some point, moved to some place in the main documentation or to the web site. On the other hand its use case overlaps with [How can I make X: Learn to fish in Smalltalk](https://github.com/nmingotti/The-Cuis-CookBook/wiki/How-can-I-make-X-%3F-Learn-to-fish-in-Smalltalk). The difference is that this document is more focused on listing resources_

## Cuis itself

### Use the latest version
Whether you are experiencing an error, an unexpected behaviour, or just a doubt, update to the latest development version. An easy way to achieve this is to run [clonePackageRepos.sh](https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev/blob/master/clonePackageRepos.sh) or [pullAllRepos.sh](https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev/blob/master/pullAllRepos.sh).

### Ensure that the latest changes are applied in the image
Either pass the `-u` option or use one of the `runCuis...` shell scripts, or do it by hand via the menu, or by evaluating `ChangeSet installNewUpdates`.

### Read commit messages

### Built-in Cuis Help
If you cannot find what you are looking for by the usual means, i.e. browsers, debuggers, searches; just in case, review some of the built-in help: World menu -> Help.
#### The Terse Guide to Cuis
#### Class comment browser (currently broken)
#### Useful expressions
#### VM Statistics
#### Space left

### Require Tests
Some Packages include tests but usually Cuis maintainers keep them separate in a sibling package. Even the base image! They are often a great starting point when you need to figure how something works, or why something doesn't.

### Erudite “books”

## GitHub
Include `org:Cuis-Smalltalk` with your search terms to look within the whole GitHub organization. If you need to narrow it down, read GitHub's help page on searching. E.g. to search only in markdown files, include `org:Cuis-Smalltalk AND language:Markdown`. If you need to widen it up, just include something like `Smalltalk AND Cuis`.

Alternatively use ripgrep or grep if you prefer to search within your local copy.

### The [Documentation directory](https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev/tree/master/Documentation) in the Git repository
This is the main project documentation, according to the official web site.

GitHub filter: `repo:Cuis-Smalltalk/Cuis-Smalltalk-Dev path:/^Documentation\//`.  

### Learning Cuis
GitHub filter: `repo:Cuis-Smalltalk/Learning-Cuis`.

### [The Cuis Cookbook](https://github.com/nmingotti/The-Cuis-CookBook/wiki)
GitHub filter: `repo:nmingotti/The-Cuis-CookBook`.
Dr. Nicola Mingotti's recipes:
>A programming language cookbook is something like StackOverflow, without the digging part and the try&pray experience. For a gentle and structured introduction to Cuis-Smalltalk, you should start with the The Cuis Book and Learning-Cuis more about this on the [References](https://github.com/nmingotti/The-Cuis-CookBook/wiki/References).

### Cuis [Wiki](https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev/wiki/) at GitHub
GitHub filter: Include `repo:Cuis-Smalltalk/Cuis-Smalltalk-Dev` with your search terms. Then click on the “wiki” results link.

## Mailing Lists

### Cuis Mailing Lists Archives

#### From May 2012 until December 2015
The original mailing list was called _Cuis_ and its archive is still hosted at [jvuletich.org](https://jvuletich.org/pipermail/cuis_jvuletich.org/). It run from May 2012 until December 2015, but it kept receiving occasional messages until June 2020.

#### From December 2015 to April 2019
The original mailing list moved to _Cuis-dev_ at cuis-smalltalk.org due to technical issues. The archives of this list seem lost, but Juan Vuletich uploaded [a backup of his e-mail inbox](https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev/blob/master/Documentation/MailList/cuis-dev_cuis-smalltalk.org.txt.zip) spanning from May 2016 until July 2020.

#### Since April 2019

Current active mailing list hosted at [cuis.st](https://lists.cuis.st/mailman/archives/cuis-dev/).

### Searching the mailing lists

Include: `site:cuis.st OR site:jvuletich.org` in your Google Seach query. Alternatively use `site:https://lists.cuis.st/mailman/archives/cuis-dev/ OR http://jvuletich.org/pipermail/cuis_jvuletich.org/` if you want to only search the mailing list archives instead of whole sites.

### TODO Merge the mailling lists archives
**If you know how to merge the archives of the three mailing lists and make them searchable with something like HyperKitty, please step up, your help is very much appreciated!**

### Squeak Mailing Lists Archives
You can search all or some of Squeak's mailing lists in a single consolidated view at https://lists.squeakfoundation.org/archives/

## Community [meetings archive](https://cuis.st/community#meetings-archive)
### Check the [YouTube playlist](https://www.youtube.com/playlist?list=PL8jfzXKiS6Xin_VUpK_QaUn_MGH2S-oPd)
### Also check [Cuisme's videos](https://www.youtube.com/@cuisme2986/videos) and inform any discrepancies  

## The Cuis Smalltalk Book
GitHub filter: `repo:Cuis-Smalltalk/TheCuisBook`.
[The Cuis Smalltalk Book](https://cuis-smalltalk.github.io/TheCuisBook/) is sort of finished in structure and scope, but it is at the same time a work in progress, in another sense. It gets updated and amended frequently, so maybe what you're looking for was added since the last time you've checked.

## Official web site [documentation page](https://cuis.st/documentation)
This is listed last because we assume we have already read it, but sometimes something may slip from our memory.

## Other video content

### Aprendiendo Smalltalk en época del COVID-19
A series of [Eleven videos](https://www.youtube.com/live/blj7itWxk2Y?si=kHP4x5TATSOgDh7M) in Spanish by Hernán Wilkinson. From the very basics to the internals of the VM. Uses Cuis almost exclusively, and a little of Gemstone/S.

### TODO: Add tutorials

### FAST YouTube channel
[Fundación Argentina de Smalltalk](https://www.fast.org.ar) keeps its [YouTube channel](https://www.youtube.com/@FASTFoundation) updated. This includes the yearly Smalltalks conference, workshops, meetings, etc. Many things directly related to Cuis Smalltalk.

## Mark Volkmann's blog pages
Mark wrote a series blog posts on Smalltalk with a focus on Cuis, the starting point is [Quick Introduction to Smalltalk](https://mvolkmann.github.io/blog/topics/#/blog/smalltalk/01-quick-introduction/) but there are many more separated by topic.

Github filter: `repo:mvolkmann/blog path:/^src\/smalltalk\//` 

## Write to the [mailing list](mailto:cuis-dev@lists.cuis.st)
After conducting your research, don't hesitate to ask your questions and/or share your insights with the community.