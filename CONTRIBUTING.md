

### Follow the steps for making contribution

- Fork the repository `https://github.com/drivevol3ssb/orca`

- Clone your forked repo which has url in following format `https://github.com/<Your Github UserName>/orca.git`

- Make a branch and follow following conventions :  [Branch naming conventions](#branch-naming-conventions)
    ```bash
    git checkout -b <branch name>
    ```

- Stage your changes
    ```bash
    git add <file name>
    ```
- Commit your changes to your branch
    ```bash
    git commit -m <commit message>
    ```

- Push your changes to your branch
    ```bash
    git push origin <branch name>
    ```

- Add upstream repository to sync your forked repository and original repository
    ```bash
    git remote add upstream https://github.com/drivevol3ssb/orca.git
    ```

- There are two ways to sync your forked repository
    - Merge
    ```bash
    git fetch upstream
    git checkout main
    git merge upstream/main
    git checkout <branch name>
    git merge main
    ```
    - rebase
    ```bash
    git fetch upstream
    git checkout main
    git rebase upstream/main
    git checkout <branch name>
    git rebase main
    ```
- Go to github and create PR

- Refer to the issue number inside PR description by using keywords such as Fixes #<issue number> , Closes #<issue number>, Resolves #<issue number>

- Wait till review of your PR, make necessary changes told by repository maintainers

- Merge the PR once it is approved

--- 

### Branch naming conventions

We use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix      | Use for               |
| ----------- | --------------------- |
| `feat:`     | New feature           |
| `fix:`      | Bug fix               |
| `docs:`     | Documentation changes |
| `refactor:` | Code restructuring    |
| `style:`    | Formatting only       |
| `test:`     | Adding/fixing tests   |
| `chore:`    | Build process changes |

Example: `feat: add Google authentication to login page`

---

































