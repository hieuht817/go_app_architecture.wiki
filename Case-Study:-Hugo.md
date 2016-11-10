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
### Source Organization


## Content

## Themes

## Templates

## Taxanomies

## Extras

## Tutorials

## Tools

## Cmd
