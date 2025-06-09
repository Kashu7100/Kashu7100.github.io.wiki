## Why use Git in research? 
To enable collaboration and track contributions, it's important to have a system in place that allows for **remote backups** and **the ability to revert to previous versions**. This not only ensures that no work is lost but also provides a sense of security for those involved in the project. Additionally, a collaborative system that facilitates transparency is crucial as it allows everyone to see who contributed what and when making it easier to ask questions or follow up on certain aspects of the project. Furthermore, such a system facilitates project management by providing a platform for sharing and collaboration, which in turn leads to increased efficiency and productivity. By having the ability to see exactly who wrote what on a particular day, everyone involved in the project can stay up-to-date and work together toward achieving their goals.

## A Git branching model
A successful git branching model introduced in [[1](https://meltingrabbit.com/blog/article/2020052701/)] utilizes two types of branches with unlimited and limited lifetime:

**The main branches**: `main` and `develop`.

**Supporting branches**: `feature`, `release`, or `hotfix`  branches.

### Using feature branch

The feature branch is used to develop new features for future releases. 

* when starting work on a new feature, branch off from the `develop` branch.
  ```bash
  git checkout -b feat/new_feature develop
  (add new feature / test new feature)
  git add . 
  git commit -m "new feature"
  ```

* finished features may be merged into the `develop` branch as:

  ```bash
  git checkout develop
  git merge --no-ff feat/new_feature # do not fast-forward
  git branch -d feat/new_feature # deleted brach new_feature
  git push origin develop
  ```

* if you need to merge the specific commit with your branch, run the `git cherry-pick` command:
  ```bash
  git cherry-pick <sha1-commit-hash>  
  ```

## Pulling a Pull Request Branch into Your Local Fork
1. Configure the Upstream Repository
```bash
git remote add upstream [URL_OF_ORIGINAL_REPO]
git remote -v # verify that the upstream remote has been added successfully
```
2. Fetch the Pull Request Data
```bash 
git fetch upstream pull/[PR_ID]/head:[LOCAL_BRANCH_NAME]
```





## Logging with the commit hash 
It is good practice to keep track of the performance of the network associated with the commit hash. We can obtain the current commit hash from the Python using following code: 
```python
def get_git_revision_short_hash() -> str:
    import subprocess
    return subprocess.check_output(['git', 'rev-parse', '--short', 'HEAD']).decode('ascii').strip()
```



## Settings
### Extensions in VS code
- [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph): View a Git Graph of your repository, and perform Git actions from the graph.
- [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory): View git log, file history, compare branches or commits

### save username and password in git
> This method saves the credentials in **plaintext** on your PC's disk.
run
```bash
git config --global credential.helper store
```
then `git pull`