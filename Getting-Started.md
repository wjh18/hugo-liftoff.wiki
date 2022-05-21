# Prerequisites

* Hugo version 0.99.0+ extended (required). Most features will likely work fine on older versions but aren't fully tested.
* git (recommended)
* Netlify hosting (optional but recommended). This theme has a handful of features that play well with Netlify such as a NetlifyCMS integration with sample config, Netlify Forms, Netlify security headers / redirects, and basic Netlify Functions support.
* npm (optional). Not necessary unless utilizing PostCSS, Autoprefixer or Netlify Functions.

# Installation

These instructions are similar to those found in the [Hugo Quickstart](https://gohugo.io/getting-started/quick-start/).

## Add theme

Enter the following commands to install the theme.

```
hugo new site my-new-site
cd my-new-site
git init
git submodule add https://github.com/wjh18/hugo-liftoff.git themes/hugo-liftoff
```

Add `theme = 'hugo-liftoff'` to your `config.toml`.

Start the development server with `hugo server` and navigate to `localhost:1313` in your browser.

You should see a skeleton of the theme running. Don't worry if it looks barebones now. Once we add the recommended config files to the project it will start to look better.

## Add `.gitignore`, stage files, commit, and push

Note: These are all very basic git operations but I wanted to add this section for completeness and to help less technical users.

Here's a simple `.gitignore` file that I use for my own site. Add it to the root of your project so you don't accidentally commit any unnecessary files.

```
### Hugo ###
/public/
/resources/_gen/
.hugo_build.lock
# Hugo Pipes
/assets/jsconfig.json
hugo_stats.json
# Hugo executable may be added to repository
hugo.exe
hugo.darwin
hugo.linux

### JS ###
/node_modules

### System
.DS_Store
```

Next, create a new remote repository, add it as a remote and commit/push your changes.

```
git status
git add .
git commit -m "first commit"
git remote add origin https://github.com/<user>/<repo-name>.git
git push -u origin master
```

# Example Config & Content

Hugo Liftoff has example config and content files included to get you started quickly. Here's how to add them.

* First, delete the existing `config.toml` and `content` directory in the root of your project.
* Copy the entire `config` and `content` directories within `themes/hugo-liftoff/exampleSite/` and paste them into the root of your project. Ignore the `static` folder for now, those files are for the NetlifyCMS setup.
* Run the development server again and you should see a more complete site now.

## Next steps

In the next section, we'll start customizing our config and site content.