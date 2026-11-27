# Examples

Ready-to-use example scripts for common SkGit workflows.

## Auto-Deploy Scripts on Push

Automatically deploy Skript scripts to your server when you push to GitHub.

### Server-Side: Auto-Pull on Command

```skript
# commands.sk
command /deploy:
    permission: skgit.deploy
    trigger:
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        # Fetch latest changes
        git fetch from origin in {_repo}
        
        # Check if behind
        set {_commits::*} to commits of {_repo} from "HEAD" to "origin/main"
        if size of {_commits::*} is 0:
            send "&aAlready up to date!"
            stop
        
        # Pull changes
        git pull from origin branch main in {_repo}
        
        # Reload scripts
        skript reload all scripts
        
        send "&aSuccessfully deployed &e%size of {_commits::*}% &acommits!"
```

### GitHub Actions: Auto-Deploy on Push

Create `.github/workflows/deploy.yml` in your scripts repository:

```yaml
name: Deploy Scripts

on:
  push:
    branches: [main]
    paths:
      - 'scripts/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /path/to/server
            ./deploy-scripts.sh
```

Server-side deploy script (`deploy-scripts.sh`):

```bash
#!/bin/bash
cd /path/to/server
git -C plugins/Skript/scripts pull origin main
# Send reload command via RCON or similar
echo "skript reload all scripts" | nc localhost 25575
```

***

## Backup Scripts to GitHub

Automatically backup your Skript scripts to a GitHub repository.

### Daily Backup Script

```skript
# backup.sk
every 24 hours:
    # Initialize repo if needed
    if not git is clean in {_backupRepo}:
        # Or initialize fresh
        git init in "backups/scripts"
        set {_backupRepo} to last initialized git repository
        git remote add origin "https://github.com/username/script-backups.git" in {_backupRepo}
    
    # Copy current scripts to backup dir
    run command "cp -r plugins/Skript/scripts/* backups/scripts/"
    
    # Commit and push (use directory name for recursive add)
    git add "backups/scripts" in {_backupRepo}
    git commit "Auto-backup: %date%" in {_backupRepo}
    git push to origin branch main in {_backupRepo}
    
    broadcast "&a[Backup] Scripts backed up to GitHub"
```

### Manual Backup Command

```skript
command /backup <text=main>:
    permission: skgit.backup
    trigger:
        set {_branch} to arg-1
        
        git init in "backups/scripts"
        set {_repo} to last initialized git repository
        git remote add origin "https://github.com/username/script-backups.git" in {_repo}
        
        run command "cp -r plugins/Skript/scripts/* backups/scripts/"
        
        git add "backups/scripts" in {_repo}
        git commit "Manual backup: %date% (branch: %{_branch}%)" in {_repo}
        git push to origin branch %{_branch}% in {_repo}
        
        send "&aBackup pushed to branch &e%{_branch}%"
```

***

## Version Control for Config Files

Track changes to your server configuration files.

```skript
# config-versioning.sk
command /config <text=commit|push|status>:
    permission: skgit.config
    trigger:
        set {_action} to arg-1
        
        git init in "config-backup"
        set {_repo} to last initialized git repository
        git remote add origin "https://github.com/username/config-backup.git" in {_repo}
        
        # Copy configs
        run command "cp plugins/*/config.yml config-backup/ 2>/dev/null || true"
        run command "cp -r plugins/Skript/scripts config-backup/ 2>/dev/null || true"
        
        if {_action} = "commit":
            git add "config-backup" in {_repo}
            git commit "Config update: %date%" in {_repo}
            send "&aCommitted config changes"
            
        else if {_action} = "push":
            git push to origin branch main in {_repo}
            send "&aPushed config changes to GitHub"
            
        else if {_action} = "status":
            set {_status::*} to git status of {_repo}
            send "&eConfig repo status:"
            loop {_status::*}:
                send "&7- %loop-value%"
```

***

## Multi-Server Sync

Keep scripts synchronized across multiple servers.

### Server A (Primary) - Push Changes

```skript
# sync-primary.sk
command /sync push:
    permission: skgit.sync
    trigger:
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        git add "plugins/Skript/scripts" in {_repo}
        
        if git is clean in {_repo}:
            send "&cNo changes to sync"
            stop
        
        git commit "Sync from primary: %date%" in {_repo}
        git push to origin branch main in {_repo}
        
        send "&aPushed changes to GitHub"
        send "&eRun '/sync pull' on other servers"
```

### Server B (Secondary) - Pull Changes

```skript
# sync-secondary.sk
command /sync pull:
    permission: skgit.sync
    trigger:
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        git fetch from origin in {_repo}
        
        set {_commits::*} to commits of {_repo} from "HEAD" to "origin/main"
        if size of {_commits::*} is 0:
            send "&aAlready in sync"
            stop
        
        git pull from origin branch main in {_repo}
        skript reload all scripts
        
        send "&aPulled &e%size of {_commits::*}% &acommits and reloaded scripts"
```

### GitHub Actions: Notify Secondary Servers

```yaml
# .github/workflows/notify-sync.yml
name: Notify Sync

on:
  push:
    branches: [main]

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Secondary Server Pull
        run: |
          curl -X POST "https://api.secondary-server.com/webhook/git-sync" \
            -H "Authorization: Bearer ${{ secrets.WEBHOOK_TOKEN }}" \
            -d '{"action": "pull"}'
```

***

## Release Management

Create releases from your scripts repository.

```skript
# release.sk
command /release <text=major|minor|patch> <text>:
    permission: skgit.release
    trigger:
        set {_type} to arg-1
        set {_message} to arg-2
        
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        # Get current tag
        set {_tags::*} to tags of {_repo}
        set {_latest} to last element of {_tags::*}
        if {_latest} is not set:
            set {_latest} to "v0.0.0"
        
        # Parse version
        set {_parts::*} to {_latest} split by "."
        set {_major} to {_parts::1} parsed as integer
        set {_minor} to {_parts::2} parsed as integer
        set {_patch} to {_parts::3} parsed as integer
        
        if {_type} = "major":
            add 1 to {_major}
            set {_minor} to 0
            set {_patch} to 0
        else if {_type} = "minor":
            add 1 to {_minor}
            set {_patch} to 0
        else:
            add 1 to {_patch}
        
        set {_newTag} to "v%{_major}%.%{_minor}%.%{_patch}%"
        
        # Create tag
        git tag %{_newTag}% "%{_message}%" in {_repo}
        git push to origin tag %{_newTag}% in {_repo}
        
        send "&aCreated release &e%{_newTag}%"
        send "&7Message: &f%{_message}%"
```

***

## Issue Tracking Integration

Create GitHub issues from in-game bug reports.

```skript
# issues.sk
command /report <text>:
    permission: skgit.report
    trigger:
        set {_issue} to arg-1
        set {_player} to player's name
        set {_time} to date
        
        # This requires GitHub API - use a webhook
        run command "curl -X POST 'https://api.github.com/repos/username/repo/issues' \
            -H 'Authorization: token ${{ secrets.GITHUB_TOKEN }}' \
            -H 'Accept: application/vnd.github.v3+json' \
            -d '{\"title\": \"[In-Game] %{_issue}%\", \"body\": \"Reported by %{_player}% at %{_time}%\", \"labels\": [\"bug\", \"in-game\"]}'"
        
        send "&aIssue reported to GitHub!"
        send "&7Check: &ehttps://github.com/username/repo/issues"
```

***

## Scheduled Tasks

Use SkGit in scheduled tasks for maintenance.

```skript
# maintenance.sk
# Weekly cleanup - every Sunday at 3 AM
on time 03:00:
    if day of week = "sunday":
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        # Clean up untracked files older than 30 days
        git clean -f -d --dry-run in {_repo}
        
        # Aggressive garbage collection
        git gc --aggressive in {_repo}
        
        broadcast "&a[Maintenance] Weekly git cleanup completed"
```

***

## Using with Skript Variables

Persist complex data structures using git.

```skript
# data-persistence.sk
command /savedata <text>:
    permission: skgit.data
    trigger:
        set {_key} to arg-1
        
        # Save variable to file
        set {_file} to "data/%{_key}%.json"
        save {data::%{_key}%} to {_file}
        
        # Commit to git
        git init in "data-store"
        set {_repo} to last initialized git repository
        git remote add origin "https://github.com/username/data-store.git" in {_repo}
        
        git add %{_file}% in {_repo}
        git commit "Update %{_key}%: %date%" in {_repo}
        git push to origin branch main in {_repo}
        
        send "&aSaved &e%{_key}% &ato GitHub"

command /loaddata <text>:
    permission: skgit.data
    trigger:
        set {_key} to arg-1
        
        git init in "data-store"
        set {_repo} to last initialized git repository
        git pull from origin branch main in {_repo}
        
        set {_file} to "data/%{_key}%.json"
        if file "%{_file}%" exists:
            load {data::%{_key}%} from {_file}
            send "&aLoaded &e%{_key}% &afrom GitHub"
        else:
            send "&cNo data found for &e%{_key}%"
```

***

## Download Examples In-Game

Use the built-in examples command:

    /skgit examples                    # List all examples
    /skgit examples auto-deploy        # Save auto-deploy example
    /skgit examples backup             # Save backup example
    /skgit examples config-versioning  # Save config versioning example
    /skgit examples sync               # Save multi-server sync example
    /skgit examples release            # Save release management example
    /skgit examples data-persistence   # Save data persistence example

Each example saves as a `.sk` file in your `plugins/Skript/scripts/` folder.

***

## See Also

*   [Getting Started](Getting-Started) - Basic setup
*   [Syntax Reference](Syntax-Reference) - Complete syntax docs
*   [Configuration](Configuration) - Config options
*   [GitHub Actions Generator](GitHub-Actions-Generator) - Generate workflows
