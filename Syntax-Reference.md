# Syntax Reference

Complete list of all SkGit effects, expressions, and conditions.

## Effects

### Repository Management

#### `git init[ialize] [(to|at|in) (root [dir[ectory]]|[dir[ectory]] %-string%)]`

Creates an empty Git repository or reinitializes an existing one.

**Patterns:**

*   `git init`
*   `git initialize`
*   `git init in "path/to/dir"`
*   `git init at root`
*   `git init at {_variable}`

**Example:**

```skript
git init in "plugins/Skript/scripts"
```

***

#### `git clone %string% [(to|at|in) (root [dir[ectory]]|[dir[ectory]] %-string%)]`

Clones a remote git repository to a directory.

**Patterns:**

*   `git clone "https://github.com/user/repo.git"`
*   `git clone "https://github.com/user/repo.git" to "plugins/MyRepo"`
*   `git clone "https://github.com/user/repo.git" to root`

**Example:**

```skript
git clone "https://github.com/ryanpeng69/SkGit.git" to "plugins/SkGit"
```

***

### File Operations

#### `git add %strings% [in %-repository%]`

Adds file contents to the staging area.

> **Note**: JGit does not support fileglobs (e.g., `*.sk`). Use a directory name to add all files in that directory recursively (e.g., `git add "scripts"` adds all files under `scripts/`).

**Patterns:**

*   `git add "file.txt"`
*   `git add "file1.txt", "file2.txt"`
*   `git add "scripts" in {_repo}`

**Example:**

```skript
git add "plugins/Skript/scripts"
git add "config.yml", "README.md" in {_repo}
```

***

#### `git remove %strings% [in %-repository%]`

Removes files from the working tree and index.

> **Note**: JGit does not support fileglobs. Use directory names or explicit file paths.

**Patterns:**

*   `git remove "old-file.txt"`
*   `git remove "temp" in {_repo}`

***

#### `git reset [(hard|soft|mixed)] [in %-repository%]`

Resets current HEAD to the specified state.

**Patterns:**

*   `git reset`
*   `git reset hard`
*   `git reset soft in {_repo}`

**Modes:**

*   `soft` - Keeps changes in staging area
*   `mixed` (default) - Unstages changes, keeps in working directory
*   `hard` - Discards all changes

***

### Commit Operations

#### `git commit %string% [in %-repository%]`

Records changes to the repository.

**Patterns:**

*   `git commit "Initial commit"`
*   `git commit "Add new feature" in {_repo}`

**Example:**

```skript
git add "scripts"
git commit "Add new Skript scripts"
```

***

### Remote Operations

#### `git remote add %string% %string% [in %-repository%]`

Adds a remote repository.

**Patterns:**

*   `git remote add origin "https://github.com/user/repo.git"`
*   `git remote add upstream "https://github.com/user/repo.git" in {_repo}`

***

#### `git remote remove %string% [in %-repository%]`

Removes a remote repository.

**Patterns:**

*   `git remote remove origin`
*   `git remote remove upstream in {_repo}`

***

#### `git fetch [(from|remote) %string%] [in %-repository%]`

Downloads objects and refs from another repository.

**Patterns:**

*   `git fetch`
*   `git fetch from origin`
*   `git fetch remote upstream in {_repo}`

***

#### `git pull [(from|remote) %string%] [(branch|ref) %string%] [in %-repository%]`

Fetches from and integrates with another repository or local branch.

**Patterns:**

*   `git pull`
*   `git pull from origin`
*   `git pull from origin branch main`
*   `git pull remote upstream branch develop in {_repo}`

***

#### `git push [(to|remote) %string%] [(branch|ref) %string%] [force] [in %-repository%]`

Updates remote refs along with associated objects.

**Patterns:**

*   `git push`
*   `git push to origin`
*   `git push to origin branch main`
*   `git push force`
*   `git push to origin branch main force in {_repo}`

***

### Branch Operations

#### `git branch %string% [in %-repository%]`

Creates a new branch.

**Patterns:**

*   `git branch "feature/new-feature"`
*   `git branch "hotfix/bug-fix" in {_repo}`

***

#### `git checkout %string% [in %-repository%]`

Switches branches or restores working tree files.

**Patterns:**

*   `git checkout "main"`
*   `git checkout "feature/new-feature" in {_repo}`
*   `git checkout -b "new-branch"` (create and checkout)

***

#### `git merge %string% [in %-repository%]`

Joins two or more development histories together.

**Patterns:**

*   `git merge "feature/new-feature"`
*   `git merge "hotfix/bug-fix" in {_repo}`

***

### Stash Operations

#### `git stash [save %string%] [in %-repository%]`

Stashes the changes in a dirty working directory away.

**Patterns:**

*   `git stash`
*   `git stash save "WIP: working on feature"`
*   `git stash in {_repo}`

***

#### `git stash pop [in %-repository%]`

Applies a stashed state and removes it from the stash list.

**Patterns:**

*   `git stash pop`
*   `git stash pop in {_repo}`

***

#### `git stash list [in %-repository%]`

Lists the stash entries.

**Patterns:**

*   `git stash list`
*   `git stash list in {_repo}`

***

## Expressions

### Repository Expressions

#### `git repo[sitory] [at|in] %string%`

Gets a Git repository at the specified path.

**Example:**

```skript
set {_repo} to git repository at "plugins/MyRepo"
```

***

#### `last [created|initialized|cloned] [git] repo[sitory]`

Gets the most recently initialized or cloned Git repository.

**Example:**

```skript
git init in "my-project"
set {_repo} to last initialized git repository
```

***

### Repository Info Expressions

#### `[the] head [of] %-repository%`

Gets the current HEAD commit of a repository.

**Example:**

```skript
set {_head} to head of {_repo}
```

***

#### `[the] remotes [of] %-repository%`

Gets all remotes of a repository.

**Example:**

```skript
set {_remotes::*} to remotes of {_repo}
```

***

#### `[the] branches [of] %-repository%`

Gets all branches of a repository.

**Example:**

```skript
set {_branches::*} to branches of {_repo}
```

***

#### `[the] commits [of] %-repository% [(from|since) %string%] [(to|until) %string%]`

Gets commits from a repository, optionally filtered by range.

**Example:**

```skript
set {_commits::*} to commits of {_repo} from "main" to "HEAD"
set {_recent::*} to commits of {_repo} since "1 week ago"
```

***

### Status Expressions

#### `[the] added [files] [of] %-repository%`

Gets added (staged) files.

***

#### `[the] changed [files] [of] %-repository%`

Gets changed (modified but not staged) files.

***

#### `[the] untracked [files] [of] %-repository%`

Gets untracked files.

***

#### `[the] removed [files] [of] %-repository%`

Gets removed files.

***

#### `[the] missing [files] [of] %-repository%`

Gets missing (deleted) files.

***

#### `[the] conflicting [files] [of] %-repository%`

Gets files with merge conflicts.

***

#### `[the] ignored [files] [of] %-repository%`

Gets ignored files.

***

#### `git (status|is clean) [of] %-repository%`

Checks if repository working tree is clean.

**Example:**

```skript
if git is clean of {_repo}:
    send "Repository is clean!"
else:
    send "Repository has uncommitted changes"
```

***

### Commit Expressions

#### `[the] author [of] %-gitcommit%`

Gets the author of a commit.

***

#### `[the] message [of] %-gitcommit%`

Gets the commit message.

***

#### `[the] time [of] %-gitcommit%`

Gets the commit time.

***

#### `[the] email [of] %-personident%`

Gets the email of a PersonIdent.

***

#### `[the] name [of] %-personident%`

Gets the name of a PersonIdent.

***

#### `[the] time zone offset [of] %-personident%`

Gets the time zone offset of a PersonIdent.

***

### Type Expressions

#### `git remote [from] %string%`

Creates a Git remote type from string.

***

#### `git repository [at] %string%`

Creates a Git repository type from string.

***

## Conditions

### `git is clean [in] %-repository%`

Checks if a repository's working tree is clean (no uncommitted changes).

**Example:**

```skript
if git is clean in {_repo}:
    send "No changes to commit"
else:
    send "There are uncommitted changes"
```

***

## Complete Example Workflow

```skript
command /deploy:
    permission: op
    trigger:
        # Initialize or get repository
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        # Add all script files (use directory name for recursive add)
        git add "plugins/Skript/scripts" in {_repo}
        
        # Check if there are changes
        if git is clean in {_repo}:
            send "&aNo changes to deploy"
            stop
        
        # Commit changes
        git commit "&eAuto-deploy: &rUpdated scripts at &6%date%"
        
        # Push to remote
        git push to origin branch main in {_repo}
        
        send "&aSuccessfully deployed scripts to GitHub!"
```

## See Also

*   [Getting Started](Getting-Started) - Basic setup guide
*   [Examples](Examples) - More complete example scripts
*   [Configuration](Configuration) - Configuration options
