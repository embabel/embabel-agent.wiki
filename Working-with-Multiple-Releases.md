# Introduction

Embabel supports both Spring Boot 3.5.x using on Spring AI 1.x and Spring Boot 4.0.x using Spring AI 2.0.x . New development, bug fixes and releases in Embable happen in branches `1.0.x` and `1.5.x` respectfully. Embabel branch `2.0.0` is reserved for forward-looking work towards the release of Embabel  v.2.0.0.

# Principles

## Bug fixes

1. Report and fix issues against the version of Embabel where the issue was first found.
2. Merge the fix to main.
3. Down-merge or backport the fix to the active release branches.

This processes of propagation of changes minimizes rework and minimizes merge conflicts.

# Main Branch

**Main Branch** - Reserved for Spring 2.x Dev stream

# Spring AI 1.x Development

**Branch - 1.0.x**

Process:

```
git fetch origin
git checkout -b 1.0.x origin/1.0.x   # if local branch doesn't exist
git pull origin 1.0.x

git checkout -b abc                  # create working branch
git add .
git commit -S -m "Your commit"

git push -u origin abc               # publish working branch, auto-create remote abc

# GitHub PR:
# Base: 1.0.x
# Compare: abc

git checkout 1.0.x
git pull origin 1.0.x                # after PR merge
```
# Which Branch should I commit to?

Recommendation:
- new feature development - **Main** branch
- bug on 1.0.x - to be committed into **main** too
- bug on **main** - may or may not be committed back to 1.0.x, depends upon bug nature
