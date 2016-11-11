# Hugo
Static Web Engine

## Highlight
### Fast
- speed: ms for entire site
- performance

### Modern
### Fun
### Simple
### Flexibly
- any URL structure
- any content organization
- any metadata format: YAML, TOML, JSON

### Portable
- download & run
- no need
  - admin privileges,
  - DB,
  - runtimes
  - intepreters
  - ext lib
- output site can deploy to
  - S3
  - Github pages
  - dropbox
  - any host...

## Quickstart
### Intro
- general-purpose website framework
  - static site generator (reads >> writes)
    - build a page when content created
    - optimized for viewing
    - great writing experience
- fast
- secure
- any hosting
- no dependencies
- no DB
- instant build times
- auto rebuild
- fast feedback loop
    - essential for designing
    - creating content
- flow
  - rendered on a computer
  - copy to HTTP server
- tools for build & test
  - built-in HTTP server: `hugo server`
  - publish: `hugo`, `baseurl`
#### Internal
- takes a src dir (files & templates) -> complete website
#### Features
- General
  - Fast: ~1ms/page
  - Cross-platform
  - Easy Installation
  - Render changes (LiveReload)
  - Theme
  - Any Host
- Organization
  - Straight
  - website sections
  - customizable URLs
  - configurable Taxanomies (categories, tags...) -> custom content org
  - sort content
  - ToC gen
  - Dynamic menu
  - Pretty URLs
  - Permalink
  - Aliases
- Content
  - Markdown (natively)
  - other: external helpers
  - TOML, YAML, JSON metadata (frontmatter)
  - customizable homepage
  - multiple content types
  - auto & user defined summaries
  - Shortcodes -> rich content inside of Markdown
  - "minutes to read"
  - wordcount
- Additional
  - Disqus
  - GA
  - RSS
  - Go, Amber, Ace HTML templates
  - Syntax Highlighting (Pygments)

### For Whom
- Writer: prefer text editor > browser
- Admin the website
- Blogger, Comopany site, Portfolio, Doc

### Install
#### Hugo
- Binary
- Compile go src
  - prerequisite
    - git
    - go 1.5+
    `go get -v github.com/spf13/hugo`

#### Pygments
- source code Highlighting
- python-based

#### Upgrading
- replace bin
- update src
`go get -u -v github.com/spf13/hugo`


### Using
- common
```sh
hugo
# run in current dir
# gen website to `public/` dir
```
- develop (instant feedback)
```sh
hugo -s ~/Code/hugo/docs
# watch fs for changes by default
# rebuild ASA change
```
- run a server & create site preview
  - implement LiveReload tech
```sh
hugo server -ws ~/Code/hugo/docs
```
- deploying
 - 0. Clean: drafts ...)
  - work around
  ```sh
  hugo server -wDs ~/Code/hugo/docs -d dev
  # use different dirs for dev and prod
  ```
 - 1. run `hugo`
 - 2. copy `public/` to production webserver
  - by FTP, WebDAV, Rsync, `git push`
  - to: S3, Firebase Hosting ...
- serve website with hugo
  - may actually deploy just source files
  - hugo gen and serve
  ```sh
  hugo server --baseURL=http://yoursite.org/ \
              --port=80 \
              --appendPort=false \
              --bind=87.245.198.50
  ```
### Configuration
- main config
  - dir structure of source files, contents, templates,
  - certain typical usage patterns
    - ?
- config files
  - in root
    - ./config.toml

    ```toml
    contentdir = "content"
    layoutdir = "layouts"
    publishdir = "public"
    builddrafts = false
    baseurl = "http://yoursite.example.com/"
    canonifyurls = true

    [taxonomies]
      category = "categories"
      tag = "tags"

    [params]
      description = "Tesla's Awesome Hugo Site"
      author = "Nikola Tesla"
    ```

    - ./config.yaml
    - ./config.json
  - precise directions
    - how render
    - manus
    - site-wide params
- OS var
  - `env HUGO_TITLE="Some Title" hugo`
- config vars

```yaml
---
archetypedir:               "archetype"
# hostname (and path) to the root, e.g. http://spf13.com/
baseURL:                    ""
# include content marked as draft
buildDrafts:                false
# include content with publishdate in the future
buildFuture:                false
# include content already expired
buildExpired:               false
# enable this to make all relative URLs relative to content root. Note that this does not affect absolute URLs.
relativeURLs:               false
canonifyURLs:               false
# config file (default is path/config.yaml|json|toml)
config:                     "config.toml"
contentdir:                 "content"
dataDir:                    "data"
defaultExtension:           "html"
defaultLayout:              "post"
# Missing translations will default to this content language
DefaultContentLanguage:     "en"
# Renders the default content language in subdir, e.g. /en/. The root directory / will redirect to /en/
DefaultContentLanguageInSubdir: false
disableLiveReload:          false
# Do not build RSS files
disableRSS:                 false
# Do not build Sitemap file
disableSitemap:             false
# Build robots.txt file
enableRobotsTXT:            false
# Do not render 404 page
disable404:                 false
# Do not inject generator meta tag on homepage
disableHugoGeneratorInject: false
# edit new content with this editor, if provided
editor:                     ""
# Enable Emoji emoticons support for page content.
# See www.emoji-cheat-sheet.com
enableEmoji:                false
# Show a placeholder instead of the default value or an empty string if a translation is missing
enableMissingTranslationPlaceholders: false
footnoteAnchorPrefix:       ""
footnoteReturnLinkContents: ""
# google analytics tracking id
googleAnalytics:            ""
languageCode:               ""
layoutdir:                  "layouts"
# Enable Logging
log:                        false
# Log File path (if set, logging enabled automatically)
logFile:                    ""
# "yaml", "toml", "json"
metaDataFormat:             "toml"
newContentEditor:           ""
# Don't sync modification time of files
noTimes:                    false
paginate:                   10
paginatePath:               "page"
permalinks:
# Pluralize titles in lists using inflect
pluralizeListTitles:        true
# Preserve special characters in taxonomy names ("Gérard Depardieu" vs "Gerard Depardieu")
preserveTaxonomyNames:      false
# filesystem path to write files to
publishdir:                 "public"
# enables syntax guessing for code fences without specified language
pygmentsCodeFencesGuessSyntax: false
# color-codes for highlighting derived from this style
pygmentsStyle:              "monokai"
# true: use pygments-css or false: color-codes directly
pygmentsUseClasses:         false
# default sitemap configuration map
sitemap:
# filesystem path to read files relative from
source:                     ""
staticdir:                  "static"
# display memory and timing of different steps of the program
stepAnalysis:               false
# theme to use (located by default in /themes/THEMENAME/)
themesdir:                  "themes"
theme:                      ""
title:                      ""
# if true, use /filename.html instead of /filename/
uglyURLs:                   false
# Do not make the url/path to lowercase
disablePathToLower:         false
# if true, auto-detect Chinese/Japanese/Korean Languages in the content. (.Summary and .WordCount can work properly in CJKLanguage)
hasCJKLanguage:             false
# verbose output
verbose:                    false
# verbose logging
verboseLog:                 false
# watch filesystem for changes and recreate as needed
watch:                      true
---
```
- Blackfriday
  - a rendering engine

### Source Organization
- single root dir
- typical structure
```
▸ archetypes/
▸ content/
▸ data/
▸ i18n/
▸ layouts/
▸ static/
▸ themes/
  config.toml
```

## Content
### Organization
- files: supported formats
- headers (front matter)
- dir structure -> default config
  - should be the same as rendered website
  - any nested level
  - top level: section
  `hugo --uglyURLs`

#### Destinations
- purposeful content organization
- reflect site structure
- control
  - front matter
    - determine the destination of a specific piece of content
    - filename (minus ext)
    - slug (=name.ext or name)
    - filepath
    - section (= type of content (default))
    - type
    - path (= section + path to file excluding slug)
    - url (= relative URL)

### Supported Formats
- external helpers
  - Asciidoc
  - reStructuredText
- based on .ext

### Front Matter
- core feature
- include meta data of the content in the file
- supported formats
  - TOML: +++
  - YAML: ---
  - JSON: {}

- variables
  - predefined
    - required
      - title
      - description
      - date
      - taxonomies
    - optional
      - aliases
      - draft
      - publishdate
      - ...
      - slug
      - url
  - user defined
  - put on .Params
    - normalize to lowercase
### Sections

#### Section Lists
- auto gen list page for each root section
- list templates

#### Sections & Types
- section is default type
  - layout

### Types
- full support for diff types
- a type
  - unique
    - set of meta data
    - template
    - auto created: `hugo new`, `archetypes`
- multi-types
  - eg: Tumblr
  - photo
  - quote
  - post
- rendered differently
#### Assigning
- default = section type
- `type`
#### Creating content of type
- auto populate front matter
- ultilizing `archetypes`

```sh
hugo new relative/path/to/content.md
```

#### Defining a type
- define
  - templates
  - archetypes
  - views

- type dir
  - /layouts/post
- single template
  - /layouts/post/single.html
- list template
  - /layouts/section/post.html
- views
  - /layouts/TYPE
- corresponding archetype
  - /archetypes/type.md

### Archetypes
- content builder
```sh
hugo new [path/to/content]
# create empty content fifle
# date, title
```
- with archetype
  - define default metadata
- pre-configured front matter
- use with `hugo new`

#### Example
1. Create an archetype

```toml
+++
tags = ["x", "y"]
categories = ["x", "y"]
+++
```
2. Using the archetype
Creating custom archetypes
#### Using a different front matter format
#### Which archetype
- archetype witn filename = content type
- archetypes/default.md
- theme
- hugo default
  - title
  - date


### Ordering
- flexible
- default
  - by weight
  - then date
  - title
  - linktitle
- specified in `list template`
- unweighted are at the end

#### Assigning weight
#### Ordering within Taxonomies

### Summaries
#### Hugo-defined
#### User-defined: auto split
#### User-defined: manual split
#### Showing Summaries
### Markdown Extras

### Multilingual Mode

### Example

## Themes

## Templates

## Taxanomies

## Extras

## Tutorials

## Tools

## Cmd
