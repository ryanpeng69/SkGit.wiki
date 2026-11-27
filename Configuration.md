# Configuration

Complete reference for SkGit configuration files.

## Main Config (`config.yml`)

Located at `plugins/SkGit/config.yml`

```yaml
# Path to credentials file (relative to server root or absolute)
credentials_path: "plugins/SkGit/credentials.yml"

# Logging configuration
log:
  # Log git actions to console
  actions: false

# Error and warning broadcast settings
send_error:
  # Send errors to server console
  console: true
  # Broadcast errors to online operators
  ops: true

send_warning:
  warnings:
    # Warn when credentials file is missing
    file_missing: true
    # Warn when credentials are not configured
    credentials: true
```

### Configuration Options

| Path | Type | Default | Description |
|------|------|---------|-------------|
| `credentials_path` | String | `plugins/SkGit/credentials.yml` | Path to credentials YAML file |
| `log.actions` | Boolean | `false` | Log all git operations to console |
| `send_error.console` | Boolean | `true` | Print errors to server console |
| `send_error.ops` | Boolean | `true` | Broadcast errors to operators |
| `send_warning.warnings.file_missing` | Boolean | `true` | Warn when credentials file missing |
| `send_warning.warnings.credentials` | Boolean | `true` | Warn when credentials not set |

### Reloading Configuration

Use the command to reload config without restart:

    /skgit reload

This reloads both `config.yml` and `credentials.yml`.

***

## Credentials Config (`credentials.yml`)

Located at `plugins/SkGit/credentials.yml` (or custom path from config)

```yaml
# Git username (GitHub username for HTTPS)
name: "your-github-username"

# Git password (Personal Access Token for HTTPS)
password: "ghp_yourPersonalAccessToken"
```

### Setting Up GitHub Credentials

1.  **Create a Personal Access Token:**
    *   Go to [GitHub Settings → Developer Settings → Personal Access Tokens](https://github.com/settings/tokens)
    *   Click "Generate new token (classic)"
    *   Give it a name (e.g., "SkGit Server")
    *   Select scopes: **`repo`** (full control of private repositories)
    *   Copy the token (starts with `ghp_`)

2.  **Configure credentials.yml:**
    ```yaml
    name: "YourGitHubUsername"
    password: "ghp_xxxxxxxxxxxxxxxxxxxx"
    ```

3.  **Reload SkGit:**
        /skgit reload

### Using SSH Authentication

For SSH, you don't need credentials.yml. Instead:

1.  Generate SSH key on server:
    ```bash
    ssh-keygen -t ed25519 -C "your-email@example.com"
    ```

2.  Add public key to GitHub:
    *   Copy `~/.ssh/id_ed25519.pub`
    *   Go to GitHub Settings → SSH Keys → New SSH Key

3.  Use SSH URLs:
    ```skript
    git clone "git@github.com:username/repo.git"
    git push to origin branch main
    ```

***

## Advanced Configuration

### Custom Credentials Path

To use a credentials file outside the plugin folder:

```yaml
# config.yml
credentials_path: "/home/minecraft/git-credentials.yml"
```

Ensure the file is readable by the server process.

### Disabling Error Broadcasts

If error broadcasts to ops are too noisy:

```yaml
# config.yml
send_error:
  console: true
  ops: false  # Disable ops broadcast

send_warning:
  warnings:
    file_missing: false
    credentials: false
```

### Enabling Action Logging

For debugging git operations:

```yaml
# config.yml
log:
  actions: true
```

This logs every git operation to console:

    [SkGit] Successfully cloned https://github.com/user/repo.git to "/home/minecraft/repo"
    [SkGit] Successfully pushed to origin/main

***

## Environment Variables (Alternative)

You can also set credentials via environment variables (higher priority than config):

```bash
export SKGIT_USERNAME="your-username"
export SKGIT_PASSWORD="ghp_yourtoken"
```

Then in `credentials.yml`:

```yaml
name: "${SKGIT_USERNAME}"
password: "${SKGIT_PASSWORD}"
```

> **Note**: Environment variable substitution requires a custom wrapper script or startup modification.

***

## Security Best Practices

1.  **Never commit credentials.yml to git** - Add to `.gitignore`
2.  **Use Personal Access Tokens**, not passwords
3.  **Use minimal scopes** - `repo` for private repos, `public_repo` for public only
4.  **Rotate tokens periodically** - GitHub allows token expiration dates
5.  **Restrict file permissions** - `chmod 600 credentials.yml`
6.  **Use separate tokens per server** - Easier to revoke if compromised

***

## Troubleshooting Configuration

### "Could not find credentials.yml"

*   Run `/skgit reload` to auto-create the file
*   Check `credentials_path` in config.yml points to correct location
*   Ensure server has write permissions to the directory

### "Credentials was not set"

*   Edit `credentials.yml` with valid username and token
*   Ensure no extra spaces or quotes around values
*   Run `/skgit reload` after editing

### "Failed to read credentials file"

*   Check file encoding (must be UTF-8)
*   Ensure YAML syntax is valid (no tabs, proper indentation)
*   Verify file permissions allow reading

### Authentication Failures

*   Verify token has `repo` scope
*   Check token hasn't expired
*   For organizations: ensure token has access to the org
*   Try with a fresh token

***

## See Also

*   [Getting Started](Getting-Started) - Initial setup guide
*   [Syntax Reference](Syntax-Reference) - Complete syntax documentation
*   [Examples](Examples) - Usage examples
