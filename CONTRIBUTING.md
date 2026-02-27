# Contributing to Tech Role Accelerator Engine

First off, thank you for considering contributing to the Tech Role Accelerator Engine! It's people like you that make open-source such a fantastic community.

## Where do I go from here?

If you've noticed a bug or have a feature request, make sure to check our [Issues](../../issues) page to see if someone else in the community has already created a ticket. If not, go ahead and make one!

## Fork & create a branch

If this is something you think you can fix, then fork the repository and create a branch with a descriptive name.

A good branch name would be (where issue #325 is the ticket you're working on):

```sh
git checkout -b 325-add-new-role-options
```

## Get the test suite running

Make sure you have the required dependencies installed and the development server running:

```sh
npm install
npm run dev
```

Before submitting your changes, ensure that the application builds and lints successfully:

```sh
npm run lint
npm run build
```

## Implement your fix or feature

At this point, you're ready to make your changes! Feel free to ask for help; everyone is a beginner at first.

## Make a Pull Request

At this point, you should switch back to your master branch and make sure it's up to date with the main repository's master branch:

```sh
git remote add upstream git@github.com:your-username/tech-role-accelerator.git
git checkout master
git pull upstream master
```

Then update your feature branch from your local copy of master, and push it!

```sh
git checkout 325-add-new-role-options
git rebase master
git push --set-upstream origin 325-add-new-role-options
```

Finally, go to GitHub and make a Pull Request.

## Keeping your Pull Request updated

If a maintainer asks you to "rebase" your PR, they're saying that a lot of code has changed, and that you need to update your branch so it's easier to merge.

To learn more about rebasing in Git, there are a lot of [good](http://git-scm.com/book/en/Git-Branching-Rebasing) [resources](https://help.github.com/articles/interactive-rebase) but here's the suggested workflow:

```sh
git checkout 325-add-new-role-options
git pull --rebase upstream master
git push --force-with-lease 325-add-new-role-options
```

## Code Style

*   We use **TypeScript** for all new files.
*   We use **Tailwind CSS** for styling.
*   Please ensure your code is formatted correctly and passes `npm run lint`.

Thank you for your contribution!
