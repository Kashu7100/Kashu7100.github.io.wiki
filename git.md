## Why use Git in research? 
To enable collaboration and track contributions: 
* acts as a remote back-up
  * it’s always possible to go back in time
  * revert to a previous version
* facilitates transparency
  * we know who to ask if we have questions later on
* facilitates project management
  * facilitates sharing and collaboration 
  * see exactly who wrote what on a particular day

## A successful Git branching model
A successful git branching model introduced in [[1](https://meltingrabbit.com/blog/article/2020052701/)] utilizes two types of branches with unlimited and limited lifetime:

**The main branches**: `master` and `develop`.

**Supporting branches**: `feature`, `release`, or `hotfix`  branches.

## Feature branch

Used to develop new features for the future release. 

* when starting work on a new feature, branch off from the `develop` branch.

  ```bash
  git checkout -b new_feature develop
  ```

* finished features may be merged into the `develop` branch to add them to the upcoming release:

  ```bash
  git checkout develop
  git merge --no-ff new_feature # do not fast-forward
  git branch -d new_feature # deleted brach new_feature
  git push origin develop
  ```

## Settings
### save username and password in git
> This method saves the credentials in **plaintext** on your PC's disk.
run
```bash
git config --global credential.helper store
```
then `git pull`