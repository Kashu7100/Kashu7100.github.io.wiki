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

## Custom Worktree

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
    cat <<'EOF'
Usage: worktree <name> [-b <base-branch>] [-p <project-dir>]

Create a new git worktree as a sibling directory of the repo root.

Arguments:
  name              Worktree and branch name

Options:
  -b <base-branch>  Base branch to create from (default: origin/main)
  -p <project-dir>  Path to a git project (default: current directory)
  -h, --help        Show this help message

The worktree is created at ../<RepoName>-<name> with branch feat-<name>.

Examples:
  worktree experiment
  worktree experiment -b origin/develop
  worktree experiment -p ~/research/myrepo
EOF
    exit 1
}

# --- Parse arguments ---
NAME=""
BASE="origin/main"
PROJECT_DIR=""

while [[ $# -gt 0 ]]; do
    case "$1" in
        -b)
            [[ $# -lt 2 ]] && { echo "Error: -b requires a branch name"; exit 1; }
            BASE="$2"
            shift 2
            ;;
        -p)
            [[ $# -lt 2 ]] && { echo "Error: -p requires a directory path"; exit 1; }
            PROJECT_DIR="$2"
            shift 2
            ;;
        -h|--help)
            usage
            ;;
        -*)
            echo "Error: unknown option '$1'"
            echo ""
            usage
            ;;
        *)
            if [[ -z "$NAME" ]]; then
                NAME="$1"
            else
                echo "Error: unexpected argument '$1'"
                echo ""
                usage
            fi
            shift
            ;;
    esac
done

[[ -z "$NAME" ]] && usage

# --- Resolve repo root ---
if [[ -n "$PROJECT_DIR" ]]; then
    REPO_ROOT="$(git -C "$PROJECT_DIR" rev-parse --show-toplevel 2>/dev/null)" || {
        echo "Error: '$PROJECT_DIR' is not inside a git repository"
        exit 1
    }
else
    REPO_ROOT="$(git rev-parse --show-toplevel 2>/dev/null)" || {
        echo "Error: current directory is not inside a git repository"
        exit 1
    }
fi

PROJECT_NAME="$(basename "$REPO_ROOT")"
WORKTREE_DIR="$(dirname "$REPO_ROOT")/${PROJECT_NAME}-${NAME}"
BRANCH="feat-${NAME}"

if [[ -d "$WORKTREE_DIR" ]]; then
    echo "Error: worktree already exists at $WORKTREE_DIR"
    exit 1
fi

# --- Create worktree ---
echo "Fetching from origin..."
git -C "$REPO_ROOT" fetch origin

echo ""
echo "Creating worktree:"
echo "  Project: $PROJECT_NAME"
echo "  Path:    $WORKTREE_DIR"
echo "  Branch:  $BRANCH"
echo "  Base:    $BASE"
echo ""

git -C "$REPO_ROOT" worktree add -b "$BRANCH" "$WORKTREE_DIR" "$BASE"

echo ""
echo "Done. cd $WORKTREE_DIR to start working."
```

The script is ready at ~/.local/bin/worktree and already in your PATH (via ~/.local/bin/env sourced in your bashrc), so no bashrc changes are needed.                                                                                                                                           
                                                                                                                                                    
  Usage:                         
```bash                                                                                                                                               
# From inside any git repo — creates sibling worktree                                                                                           
worktree experiment                                                                                                                               
                                                                                                                                                
# Specify a different base branch                                                                                                                 
worktree experiment -b origin/develop                                                                                                             
                                                                                                                                                    
# Specify a different project (don't need to cd there)                                                                                            
worktree experiment -p ~/research/unitree_rl_mjlab                                                                                                
```
                                                                                                                                                    
What it does:
- Resolves the repo root (from cwd or -p)
- Errors if not a git repo
- Fetches from origin
- Creates worktree at ../<RepoName>-<name> with branch feat-<name> based on the given base (default origin/main)

For example, running worktree experiment from this repo would create:
- Path: ~/research/unitree_rl_mjlab-experiment
- Branch: feat-experiment
- Based on: origin/main