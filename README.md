# Site ARCG.at

## Requirement

* [Install Hugo](https://gohugo.io/getting-started/installing/)
  Note: you need to install the extended version.

## Install Theme

```bash
git submodule init
git submodule update themes/tella
```

## Commit theme update

When you have made changes on the theme, you need to add the

```
git add themes/tella
```

## Run Local site

Just run

```bash
hugo server -D
```

Notice that the `-D` flag is used to rendrer draft elements.

More information [here](https://gohugo.io/commands/hugo_server/)

## Build

Just run

```bash
hugo
```

More information [here](https://gohugo.io/commands/hugo/)

## Edit data

You can edit

* general information about the site into the `config.toml` file.
* some data into `data/*.yml` files, like header or footer information
* some content into `content/**` files.
* some static assets like images into the `static/*` folder

### Create a new blog entry

You can use `hugo new blog/i-create-a-new-entry.md` command and then edit it.
Or just copy an already existing blog entry, and update the content.

### Memberdata

Memberdata of ARCG and ADL623 are not part of this repository.
To build the site including memberdata, just place the given *csv files in /static/member 
Hugo does the rest.

### Publish

To publish the site just copy the /public folder to your webserver.
