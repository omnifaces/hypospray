# Contributing

There are multiple ways to help the project:

 * Try Hypospray out and create issues for any bugs you may find.
 * Get involved in PR and issue discussions.
 * Contribute code and/or documentation.

To contribute code or documentation, please find any open issue that is unassigned (or create one if one does not seem to exist). Issues that are good for first time contributors will be explicitly labeled as such. Please check if no one is actively working on this issue and leave a comment indicating you would like to work on the issue. Then make the changes and create a PR for them.

## Creating a PR

Please keep in mind the following when creating a PR:

 * Please fork the repository and create a dedicated branch for your changes from the appropriate branch. Which branch is the most appropriate is explained in the "Branches" section below.
 * Keep the PR focused on the issue at hand. Small clean-ups along the way are allowed, but please keep them to a minimum, it's better to open separate PRs for cleanup work.
 * Please clearly described what changed in the PR description and why. Make sure to reference the corresponding issue (such as "Part of #XX" or "Closes #XX", where "XX" is the issue number).

## Branches

 * `develop` - the main development branch, most PRs should target this branch.
 * `release/x.y.z` - release branch for pre-release ramp-down on version `x.y.z`, PRs should only target this if they are required for the `x.y.z` release.
 * `hotfix/x.y.z` - Hotfix branch for the `x.y.z-1` release. PRs should only target this if they are for urgent hotfixes that need to go into the next hotfix. If in doubt, please ask a maintainer.
 * `main` - Branch containing all released changes. PRs must never target this branch.

## AI usage

At this time Hypospray is not accepting any pull requests with AI generated code or text.

Hypospray is mainly a project for learning about CDI and dependency injection, the use of AI to generate code or text goes against the stated learning goal.

AI generated text can often be difficult for humans to read, with long rambling paragraphs of text. AI may be used to translate PR descriptions and issue/PR discussions, if English is not your first language. However, the original text must be your words, not AI generated.

These AI guidelines may change in the future, but for now AI generated code and documentation are not allowed.

