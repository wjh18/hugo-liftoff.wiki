# Prerequisites

* Hugo version 0.99.0+ extended (required). Most features will likely work fine on older versions but aren't fully tested.
* git (recommended)
* Netlify hosting (optional but recommended). This theme has a handful of features that play well with Netlify such as a NetlifyCMS integration with sample config, Netlify Forms, Netlify security headers / redirects, and basic Netlify Functions support.
* npm (optional). Not necessary unless utilizing PostCSS, Autoprefixer or Netlify Functions.

# Installation

Follow the [Hugo Quickstart](https://gohugo.io/getting-started/quick-start/) instructions to get started.

`hugo new site my-new-site`

```
cd my-new-site
git init
git submodule add https://github.com/wjh18/hugo-liftoff.git themes/hugo-liftoff
```