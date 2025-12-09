### Creating a new `bot` release

1. starting from up-to-date `dev` 
```bash
git pull origin dev
```
2. switch to the release branch
```bash
git checkout release_bot
```
3. replace everything with dev's version - no merge conflicts possible
   - remove everything
    ```bash
    git rm -rf .
    ```
   - add everything from dev
   ```bash
   git checkout dev -- .
   ```
4. commit the new release
   - stage
    ```bash
   git add .
    ```
   - commit
    ```bash
   git commit -m "${VERSION}"
    ```
5. push and trigger deployment
```bash
git push origin release_bot
```

```mermaid
graph TD
    DEV[dev] -->|squash and commit; push| RELEASE[release_bot]
    RELEASE -->|triggers| WORKFLOW[deploy_bot.yml]
    WORKFLOW -->|builds| DOCKER[Docker image]
    WORKFLOW -->|push| CLOUD[fly.io]
    DOCKER --> CLOUD


style DEV fill:#30363d,stroke:#8b949e,color:#e6edf3
style RELEASE fill:#30363d,stroke:#8b949e,color:#e6edf3
style WORKFLOW fill:#db61a2,stroke:#bf4080,color:#fff
style DOCKER fill:#2496ed,stroke:#1a7dc4,color:#fff
style CLOUD fill:#7b3ff2,stroke:#5a2db8,color:#fff
```