## Introduction

Over the past few months, we've been fortunate to have a number of individuals faithfully posting issues here to Github and helping us debug problems with Kalabox. If you're interested in joining their ranks, you should [sign up](http://bit.ly/kbox-trust) to become part of the Circle of Trust.

If you are currently a Circle of Trust member or are interested in becoming one, here are some guidelines for testing Kalabox.

## 1: Install the Kalabox Binary

Make sure you are using the Kalabox binary; this is now the default method for using Kalabox, so if you have an older installation that uses NPM, you should consult the [installation guide](https://github.com/kalabox/kalabox/wiki/Normal-Installation) to use the binary.

## 2: Clear, Replicable Issues are Solid Gold!

All issues should be reported on the [main kalabox issue queue].(https://github.com/kalabox/kalabox/issues/new).

A good issue should include...

- A description of the problem.
- What operating system you're using and which Kalabox version (run `kbox version`)
- Relevant error messages (make sure to not include any private information that may be in the error message).
- Steps to recreate the issue.

Some examples of good issue reporting:

- https://github.com/kalabox/kalabox/issues/565
- https://github.com/kalabox/kalabox/issues/557

## 3: Have a Back-up Solution

Kalabox CLI is currently in alpha, meaning that it can be unstable and that there is a risk of data loss when using it. To prevent you from losing significant time in your development process, we recommend using Kalabox for one or two projects and making sure you have an alternative way of performing development should you run into a serious issue. This is a fairly remote risk now that the CLI is approaching beta, but our top priority is saving you time!
