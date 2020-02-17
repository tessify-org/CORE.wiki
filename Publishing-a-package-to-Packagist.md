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