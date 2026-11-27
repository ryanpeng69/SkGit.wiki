# Getting Started

This guide will walk you through setting up SkGit and performing your first git operations.

## Installation

### Via Modrinth

1.  Visit [SkGit on Modrinth](https://modrinth.com/plugin/SkGit/versions)
2.  Download the latest version for your Minecraft version
3.  Place the JAR in your server's `plugins` folder
4.  Restart the server

### Via GitHub Releases

1.  Visit [GitHub Releases](https://github.com/ryanpeng69/SkGit/releases)
2.  Download the latest `SkGit-<version>.jar`
3.  Place in `plugins` folder
4.  Restart the server

### Building from Source

```bash
git clone https://github.com/ryanpeng69/SkGit.git
cd SkGit
./gradlew build
# Find the JAR in build/libs/
```

## Initial Configuration

After first startup, SkGit creates a `plugins/SkGit/config.yml` file:

```yaml
# Git credentials configuration
credentials_path: "plugins/SkGit/credentials.yml"

# Logging configuration
log:
  actions: false  # Set to true to log git operations

# Error/warning broadcast settings
send_error:
  console: true   # Send errors to console
  ops: true       # Broadcast errors to ops

send_warning:
  warnings:
    file_missing: true
    credentials: true
```

## Setting Up Credentials

SkGit requires Git credentials for authenticated operations (clone, push, pull from private repos).

### Option 1: Automatic Setup (Recommended)

Run the command in-game or console:

    /skgit reload

This creates `plugins/SkGit/credentials.yml` with template content:

```yaml
name: "your-github-username"
password: "your-github-token"
```

### Option 2: Manual Setup

Edit `plugins/SkGit/credentials.yml`:

```yaml
name: "your-username"
password: "ghp_yourPersonalAccessToken"
```

> **Important**: Use a [GitHub Personal Access Token](https://github.com/settings/tokens) with `repo` scope, not your account password.

### Using SSH Keys (Advanced)

For SSH authentication, configure your SSH keys on the server and use SSH URLs:

```bash
git clone git@github.com:username/repo.git
```

## Your First Git Operations

### Initialize a Repository

```skript
# Initialize git in the server root directory
git init

# Or initialize in a specific directory
git init in "plugins/Skript/scripts"
```

### Clone a Repository

```skript
# Clone to server root
git clone "https://github.com/username/repo.git"

# Clone to specific directory
git clone "https://github.com/username/repo.git" to "plugins/MyRepo"
```

### Basic Workflow

```skript
# Initialize or clone first
git init

# Add files (use directory name to add all files recursively)
git add "plugins/Skript/scripts"

# Commit changes
git commit "Initial commit"

# Add remote
git remote add origin "https://github.com/username/repo.git"

# Push to remote
git push origin main
```

## Using the Last Repository

Many effects work with the "last initialized/cloned repository":

```skript
git init in "my-project"
set {_repo} to last initialized git repository
# Now use {_repo} in other effects (use directory name to add all files recursively)
git add "scripts" in {_repo}
git commit "Add scripts" in {_repo}
```

## Next Steps

*   [Syntax Reference](Syntax-Reference) - Complete syntax documentation
*   [Examples](Examples) - Ready-to-use scripts
*   [Configuration](Configuration) - Advanced configuration options
