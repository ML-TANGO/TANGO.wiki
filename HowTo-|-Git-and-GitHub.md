# [GitHub Getting Started](https://docs.github.com/en/get-started/quickstart/)

* [Hello World](https://docs.github.com/en/get-started/quickstart/hello-world)
* [Setup Git](https://docs.github.com/en/get-started/quickstart/set-up-git)
* [Create repo](https://docs.github.com/en/get-started/quickstart/create-a-repo)
* [Fork a repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
* [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)
* [Contibuting to projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)
* [Be social](https://docs.github.com/en/get-started/quickstart/be-social)
* [Communicating on GitHub](https://docs.github.com/en/get-started/quickstart/communicating-on-github)
* [GitHub glossary](https://docs.github.com/en/get-started/quickstart/github-glossary)
* [Git cheatshet](https://echo.etri.re.kr:8443/github.com/en/get-started/quickstart/git-cheatsheet)
  * [KR version Git Cheatsheet ](https://training.github.com/downloads/ko/github-git-cheat-sheet/)
  * [EN version Git Cheatsheet](https://training.github.com/downloads/github-git-cheat-sheet/)
* [Learning resources](https://docs.github.com/en/get-started/quickstart/git-and-github-learning-resources)

# Git, GitHub KB

## [git checkout file or folder from another branch](https://www.freecodecamp.org/news/git-checkout-file-from-another-branch/)

Git Checkout Use Case Example
You are working on a branch called **feature/A** containing a file named `utils.js`. 
You have another branch called **feature/B** with an **updated** `utils.js` file.

You want to checkout that file and bring it from the branch called **feature/B** to the branch called **feature/A**.

### Solution 1: Use the `git checkout` command

The `git checkout` command offers a simple way to get a file or a folder from another branch.

Here is the syntax to checkout a file from another branch:
```

git checkout <other-branch-name> -- path/to/your/folder
```

Here is the process to follow:

1. Checkout to the branch where you want to copy the file.

```
git checkout feature/A
```

2. Once you are on the correct branch, copy the file.

```
git checkout feature/B -- utils.js
```

3. Use the [git status](https://timmousk.com/blog/git-status/) command to ensure that the file has been copied.

4. Commit and push to a remote.

When using the checkout command, you can also get:

* A folder from another branch.
* Multiple files by specifying each one of them.

Also, note that you can get a file/folder from the stash.