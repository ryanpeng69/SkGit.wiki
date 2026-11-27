# FAQ & Troubleshooting

Frequently asked questions and common solutions.

## General Questions

### What is SkGit?

SkGit is a Skript addon that provides Git version control functionality directly in Minecraft. It uses JGit (Java Git library) so no Git installation is required on the server.

### What Minecraft versions are supported?

*   **Minimum**: PaperMC 1.21.7 (required for dialog features)
*   **Tested**: 1.21.11, 26.3
*   **Java**: 21+

### What Skript version is required?

Skript 2.15+ (uses SKR registration system)

### Where can I download SkGit?

*   [Modrinth](https://modrinth.com/plugin/SkGit/versions) (recommended)
*   [GitHub Releases](https://github.com/ryanpeng69/SkGit/releases)

***

## Installation Issues

### "Could not load SkGit" / "Class not found"

**Cause**: Missing dependencies or wrong Java version.
**Solution**:

1.  Ensure you're using **PaperMC** (not Spigot, Bukkit, or vanilla)
2.  Use **Java 21+**
3.  Ensure **Skript 2.15+** is installed
4.  Check console for specific error messages

### "SKR not found" / Registration errors

**Cause**: SKR library not loaded.
**Solution**: SKR is bundled with SkGit. If you see this error, try:

1.  Re-download the JAR from Modrinth/GitHub
2.  Ensure no other Skript addons conflict
3.  Check for duplicate JARs in plugins folder

### Plugin doesn't create config.yml

**Cause**: Permissions or filesystem issue.
**Solution**:

1.  Ensure server has write access to `plugins/SkGit/`
2.  Run `/skgit reload` to force config creation
3.  Check console for error messages on startup

***

## Credentials & Authentication

### "Credentials was not set"

**Cause**: `credentials.yml` exists but username/password are empty.
**Solution**:

1.  Edit `plugins/SkGit/credentials.yml`
2.  Add your GitHub username and Personal Access Token:
    ```yaml
    name: "YourUsername"
    password: "ghp_YourTokenHere"
    ```
3.  Run `/skgit reload`

### "Authentication failed" / "Invalid credentials"

**Cause**: Wrong username, expired token, or insufficient permissions.
**Solution**:

1.  Verify token at [GitHub Settings → Tokens](https://github.com/settings/tokens)
2.  Ensure token has **`repo`** scope (full repo access)
3.  Check token hasn't expired
4.  For organizations: ensure token has org access (request org approval if needed)

### "Could not find credentials.yml"

**Cause**: Config points to wrong path or file was deleted.
**Solution**:

1.  Run `/skgit reload` - auto-creates default credentials.yml
2.  Check `credentials_path` in `config.yml`
3.  Ensure server can read/write the path

### Can I use SSH keys instead of HTTPS tokens?

**Yes!** Configure SSH on the server:

1.  Generate key: `ssh-keygen -t ed25519`
2.  Add public key to GitHub: Settings → SSH Keys
3.  Use SSH URLs: `git@github.com:user/repo.git`
4.  No credentials.yml needed for SSH

### How do I use a Personal Access Token (PAT)?

1.  Go to [GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)](https://github.com/settings/tokens)
2.  Click "Generate new token (classic)"
3.  Name it (e.g., "SkGit Server")
4.  Select **`repo`** scope (check all repo boxes)
5.  Set expiration (recommended: 90 days)
6.  Copy token (starts with `ghp_`)
7.  Paste into `credentials.yml` as `password`

***

## Git Operations

### "Repository not found" / "Not a git repository"

**Cause**: Running git commands in non-git directory.
**Solution**:

1.  Run `git init` first, or
2.  Use `git clone` to create repository, or
3.  Specify repository in effect: `git add "file" in {_repo}`

### "Failed to push" / "Rejected" / "Non-fast-forward"

**Cause**: Remote has commits you don't have locally.
**Solution**:

```skript
# Pull first, then push
git pull from origin branch main
git push to origin branch main

# Or force push (CAREFUL - overwrites remote!)
git push to origin branch main force
```

### "Merge conflict" / "Conflicting files"

**Cause**: Local and remote changes conflict.
**Solution**:

1.  Check conflicts: `git status` → look for "conflicting"
2.  Resolve manually in files
3.  `git add` resolved files
4.  `git commit` to complete merge

### "Directory not empty" when cloning

**Cause**: Target directory exists and has files.
**Solution**:

```skript
# Clone to new/empty directory
git clone "url" to "new-empty-folder"

# Or remove existing first (careful!)
run command "rm -rf existing-folder"
git clone "url" to "existing-folder"
```

### How do I checkout a specific branch?

```skript
git checkout "branch-name"
# Or create and checkout:
git checkout -b "new-branch"
```

### How do I see commit history?

```skript
set {_commits::*} to commits of {_repo} from "main" to "HEAD"
loop {_commits::*}:
    send "&e%author of loop-value%: &f%message of loop-value%"
```

***

## Skript Integration

### How do I use git in Skript events?

```skript
on script load:
    git init in "plugins/Skript/scripts"
    set {_repo} to last initialized git repository

on skript reload:
    git add "*.sk" in {_repo}
    git commit "Auto-commit on reload: %date%" in {_repo}
```

### Can I use variables for paths?

```skript
set {_path} to "plugins/Skript/scripts/%player%.sk"
git add "%{_path}%"
```

### How do I handle errors in Skript?

```skript
try:
    git push to origin branch main
    send "&aSuccess!"
catch:
    send "&cFailed: %error%"
```

### Does SkGit work with Skript's `run command`?

Yes, but prefer native SkGit effects for better error handling:

```skript
# Good (native)
git push to origin branch main

# Works but less control
run command "git push origin main"
```

***

## Performance & Limits

### Is SkGit thread-safe?

**Current limitation**: The "last repository" (`last initialized git repository`) is stored in a **global static variable**. In high-concurrency scenarios (multiple players running git commands simultaneously), this may cause race conditions.

**Workaround**: Always capture the repository immediately:

```skript
git init in "path"
set {_repo} to last initialized git repository
# Use {_repo} immediately, don't rely on "last" later
```

### Large repositories?

JGit loads entire repo into memory. For very large repos (>1GB):

*   Consider shallow clones (not yet supported)
*   Use sparse checkout (not yet supported)
*   Regular `git gc` helps

### Rate limiting?

GitHub API has rate limits. SkGit uses git protocol (not API) for most operations, so limits are higher. For API calls (issues, releases), implement caching.

***

## Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `Could not read from remote repository` | Wrong URL, no auth, no network | Check URL, credentials, internet |
| `Permission denied (publickey)` | SSH key not authorized | Add public key to GitHub |
| `Repository not found` | Wrong path, not initialized | Run `git init` or `git clone` |
| `Not a valid repository` | Corrupted .git folder | Delete .git and re-init |
| `Timeout` | Slow network, large repo | Increase timeout, use shallow clone |
| `Out of memory` | Repo too large for heap | Increase Java heap: `-Xmx2G` |

***

## Advanced Usage

### Using with Multiple Repositories

```skript
# Each repo needs its own variable
git init in "repo1"
set {_repo1} to last initialized git repository

git init in "repo2"
set {_repo2} to last initialized git repository

# Use specific repo variable
git add "file" in {_repo1}
git add "file" in {_repo2}
```

### Automating with Skript Tasks

```skript
every 1 hour:
    git init in "plugins/Skript/scripts"
    set {_repo} to last initialized git repository
    git fetch from origin in {_repo}
    set {_commits::*} to commits of {_repo} from "HEAD" to "origin/main"
    if size of {_commits::*} > 0:
        git pull from origin branch main in {_repo}
        skript reload all scripts
```

### Custom Git Commands

For unsupported git commands, use `run command`:

```skript
run command "git -C plugins/Skript/scripts log --oneline -10"
```

***

## Getting Help

### Before Reporting an Issue

1.  Check this FAQ
2.  Search [GitHub Issues](https://github.com/ryanpeng69/SkGit/issues)
3.  Try latest version
4.  Include:
    *   SkGit version (`/skgit`)
    *   PaperMC version (`/version`)
    *   Skript version (`/skript version`)
    *   Full error message
    *   Steps to reproduce

### Support Channels

*   **GitHub Issues**: [Bug reports, feature requests](https://github.com/ryanpeng69/SkGit/issues)
*   **Discord**: [SkUnity Discord](https://discord.gg/EuB8kMDuGJ) - #skgit channel
*   **Documentation**: [SkDocs](https://skdocs.org/docs?addon=SkGit) | [SkriptHub](https://skripthub.net/docs/?addon=SkGit)

### Contributing

*   Fork the repo
*   Make changes
*   Submit PR
*   See [CONTRIBUTING.md](https://github.com/ryanpeng69/SkGit/blob/main/CONTRIBUTING.md) (if exists)

***

## See Also

*   [Getting Started](Getting-Started) - Basic setup
*   [Syntax Reference](Syntax-Reference) - All commands
*   [Configuration](Configuration) - Config options
*   [Examples](Examples) - Ready-to-use scripts
