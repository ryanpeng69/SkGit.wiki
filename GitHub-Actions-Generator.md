# GitHub Actions Generator

SkGit includes a built-in GitHub Actions workflow generator that creates CI/CD workflows for your Skript projects directly from in-game commands.

## Overview

The generator creates workflow files for:

*   **Testing** - Syntax validation and linting
*   **Deployment** - Auto-deploy to servers
*   **Releases** - Automated versioning and releases
*   **Code Quality** - Skript syntax checking

## Usage

### In-Game Command

```skript
/skgit ghactions <type> [options]
```

### Available Types

| Type | Description |
|------|-------------|
| `test` | Generate syntax test workflow |
| `deploy` | Generate deployment workflow |
| `release` | Generate release workflow |
| `full` | Generate complete CI/CD pipeline |

## Generated Workflows

### Test Workflow (`test`)

Generates `.github/workflows/test.yml`:

```yaml
name: Test Skript Scripts

on:
  push:
    branches: [main, develop]
    paths:
      - 'scripts/**'
  pull_request:
    branches: [main]
    paths:
      - 'scripts/**'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
          
      - name: Cache Skript
        uses: actions/cache@v4
        with:
          path: ~/.gradle/caches
          key: skript-${{ hashFiles('scripts/**') }}
          
      - name: Validate Skript Syntax
        run: |
          # Download Skript
          curl -L -o skript.jar https://github.com/SkriptLang/Skript/releases/latest/download/Skript.jar
          
          # Test parse all scripts
          for file in scripts/*.sk; do
            java -jar skript.jar --parse "$file" || exit 1
          done
          
      - name: Check for Common Issues
        run: |
          # Check for deprecated syntax
          grep -r "deprecated" scripts/ && echo "::warning::Deprecated syntax found" || true
          
          # Check for TODO/FIXME
          grep -r "TODO\|FIXME" scripts/ && echo "::notice::TODO/FIXME comments found" || true
```

### Deploy Workflow (`deploy`)

Generates `.github/workflows/deploy.yml`:

```yaml
name: Deploy Scripts

on:
  push:
    branches: [main]
    paths:
      - 'scripts/**'
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      
      - name: Deploy to Server
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          port: ${{ secrets.SERVER_PORT }}
          script: |
            cd ${{ secrets.SERVER_PATH }}
            
            # Pull latest scripts
            git -C plugins/Skript/scripts pull origin main
            
            # Reload scripts via RCON
            echo "skript reload all scripts" | nc localhost ${{ secrets.RCON_PORT }}
            
            # Or use a plugin like RCON
            # rcon-cli -H localhost -P ${{ secrets.RCON_PORT }} -p ${{ secrets.RCON_PASSWORD }} "skript reload all scripts"
```

### Release Workflow (`release`)

Generates `.github/workflows/release.yml`:

```yaml
name: Create Release

on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:
    inputs:
      version:
        description: 'Version (e.g., v1.0.0)'
        required: true
        type: string
      notes:
        description: 'Release notes'
        required: false
        type: string

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      - name: Generate Changelog
        id: changelog
        uses: mikepenz/release-changelog-builder-action@v4
        with:
          configuration: |
            changelog:
              template: |
                ## Changes
                {{#each commits}}
                - {{this.message}} ({{this.author.login}})
                {{/each}}
                
      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          tag_name: ${{ github.ref_name }}
          name: Release ${{ github.ref_name }}
          body: ${{ steps.changelog.outputs.changelog }}
          draft: false
          prerelease: ${{ contains(github.ref_name, 'rc') || contains(github.ref_name, 'beta') || contains(github.ref_name, 'alpha') }}
          files: |
            scripts/*.sk
```

### Full CI/CD Pipeline (`full`)

Generates complete pipeline with all workflows plus:

*   `.github/workflows/ci.yml` - Continuous integration
*   `.github/workflows/cd.yml` - Continuous deployment
*   `.github/dependabot.yml` - Dependency updates
*   `.github/CODEOWNERS` - Code ownership
*   `.github/pull_request_template.md` - PR template

## Customization

### Environment Variables

Set these in GitHub repository secrets:

| Secret | Description | Required For |
|--------|-------------|--------------|
| `SERVER_HOST` | Server IP/hostname | deploy |
| `SERVER_USER` | SSH username | deploy |
| `SERVER_SSH_KEY` | Private SSH key | deploy |
| `SERVER_PORT` | SSH port (default 22) | deploy |
| `SERVER_PATH` | Server root directory | deploy |
| `RCON_PORT` | RCON port | deploy |
| `RCON_PASSWORD` | RCON password | deploy |
| `GITHUB_TOKEN` | Auto-provided | release |

### Custom Templates

Create `.skgit/workflows/custom.yml` to override templates:

```yaml
# Custom test workflow template
test:
  name: "Custom Test"
  on:
    push:
      branches: [main]
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - name: Custom test step
          run: echo "Running custom tests..."
```

## Integration with SkGit

### Auto-Generate on Commit

```skript
# Auto-generate workflows when scripts change
on git commit:
    if commit message contains "[gha]":
        run skript command "/skgit ghactions full"
        send "&aGenerated GitHub Actions workflows"
```

### Validate Before Push

```skript
command /validate:
    trigger:
        git init in "plugins/Skript/scripts"
        set {_repo} to last initialized git repository
        
        # Run syntax check (bash glob is fine here)
        run command "java -jar skript.jar --parse plugins/Skript/scripts/*.sk"
        
        if result = 0:
            send "&aAll scripts valid!"
            git push to origin branch main in {_repo}
        else:
            send "&cSyntax errors found, push aborted"
```

## Example: Complete Project Setup

### 1. Initialize Repository

```skript
git init in "plugins/Skript/scripts"
git remote add origin "https://github.com/username/my-skript-project.git"
```

### 2. Generate Workflows

```skript
/skgit ghactions full
```

### 3. Configure Secrets

Go to GitHub repo → Settings → Secrets and variables → Actions:

*   Add `SERVER_HOST`, `SERVER_USER`, `SERVER_SSH_KEY`, etc.

### 4. Push and Test

```skript
git add "plugins/Skript/scripts"
git commit "Initial commit with CI/CD"
git push to origin branch main
```

### 5. Create Release

```skript
# Tag and push
git tag "v1.0.0" "Initial release"
git push to origin tag "v1.0.0"
```

## Best Practices

1.  **Branch Protection**: Enable branch protection rules on `main`
2.  **Required Checks**: Require test workflow to pass before merge
3.  **Environment Separation**: Use different workflows for dev/staging/prod
4.  **Secret Rotation**: Rotate SSH keys and tokens regularly
5.  **Workflow Versioning**: Pin action versions (e.g., `actions/checkout@v4`)

## Troubleshooting

### "Workflow not triggering"

*   Check `on:` conditions match your branch/tag names
*   Verify file paths in `paths:` filter
*   Check Actions tab for workflow runs

### "SSH connection failed"

*   Verify `SERVER_SSH_KEY` is correct (private key, not public)
*   Check server allows SSH key authentication
*   Verify `SERVER_HOST` and `SERVER_PORT`

### "Permission denied on deploy"

*   Ensure SSH user has write access to server path
*   Check file ownership/permissions on server
*   Verify RCON credentials if using RCON

### "Skript syntax check fails"

*   Ensure Skript version matches your server
*   Check for Skript addon dependencies
*   Some syntax requires specific Skript versions

***

## See Also

*   [Examples](Examples) - Deploy and sync examples
*   [Syntax Reference](Syntax-Reference) - Git commands
*   [Configuration](Configuration) - Setting up credentials
