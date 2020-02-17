## Introduction

Before a package you've developed is available to the world through composer you'll have to register it on [Packagist](https://www.packagist.org). Here's how.

## Create an account on packagist

Create an account on packagist, either manually or through your GitHub account.

## Submit your package

Click the "Submit" button in the navigation at the top and fill in your repository's URL.
The vendor & name defined in your composer.json file will be used and after confirming your package will be registered.

## Setup a hook

Follow the guide available on [Packagist](https://packagist.org/about) to setup a hook which will automatically sync your code with packagist.

## Make updates

When you update your package use tags for versioning instead of hardcoding them in your composer.json.

```
git tag v1.0.0
git push origin v1.0.0
```

That way composer can track the releases of your package and people can load in specific versions.

## Changing a tag

Just released something and then encountered 2 bugfixes? Instead of dedicating an entire new release to a few bugfixes you can move the tag up to the latest commit by performing the following steps:

1. Delete the tag on any remote using the following command:

```
git push origin :refs/tags/[tagnamehere]
```

2. Then force the tag on the latest commit:

```
git tag -fa [tagnamehere]
```

3. Finally push your new tag to the repository:

```
git push origin master --tags
``