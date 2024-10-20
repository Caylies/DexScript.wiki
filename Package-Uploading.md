# Uploading a package

As of version 0.4.3, DexScript can install packages via the `b.install` command. To ensure DexScript can install a package you upload, follow the guide below.

## Package.yml

In the DexScript GitHub repository, open a folder called `examples`, and copy the `package.yml` file. 
The `package.yml` file ensures your repository is compatible with DexScript, adding features such as a package description, version, etc. It also allows your package to be installed via DexScript.

In your package GitHub repository, add a new file called `package.yml` and paste the contents of the example file into the new file. Edit the corresponding fields with the values that correlate with your package.

## Package fields

* `name` - The name of your package that aligns with the package folder name.
* `version` - The version of your package.
* `description` - The description of your package. The description will be displayed when someone uses the `b.about` command.
* `author` - The author of the package.
* `logo` (OPTIONAL) - The thumbnail displayed when someone uses the `b.about` command.
* `color` (OPTIONAL) - The embed color when someone uses the `b.about` command.
* `restart` - Determines if someone needs to restart their bot to use your package.
* `supported` - The supported forks your package supports. If your package doesn't support CarFigures, your `supported` field would only include ballsdex.
* `files` - The files installed when someone installs your package. Every file will be installed in your package folder.

## Package example

Below is an example of a `package.yml` file. It is the `package.yml` file in the `examples` folder but without the comments.

```yml
name: My Package
version: 0.1

description: >
  This is a `package.yml` example file!

author: dot_zz

logo: https://i.imgur.com/uKfx0qO.png
color: 03BAFC
restart: false

supported:
  - ballsdex
  - carfigures

files:
  - __init__.py
  - cog.py
```