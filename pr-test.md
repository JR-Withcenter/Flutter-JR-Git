# MD LOG

Name: Johnrich A Tamano

## Steps Performed

1. Cloned the repository.
2. Created a new branch:
   ```bash
   git checkout -b stuff-md
   ```
3. Created a Markdown file (`stuff.md`).
4. Staged the file:
   ```bash
   git add stuff.md
   ```
5. Committed the changes:
   ```bash
   git commit -m "Add stuff.md"
   ```
6. Attempted to push the branch:
   ```bash
   git push -u origin stuff-md
   ```
7. Received a **403 Permission Denied** because I don't have write access to the original repository.
8. Forked the repository to my GitHub account.
9. Learned that a Pull Request requires a **remote branch** on GitHub.
10. Next step is to push the branch to my fork and create a Pull Request from:
    ```
    JR-Withcenter/Flutter-JR-Git (stuff-md)
            ↓
    withcenterdev3/flutter-dev-git (main)
    ```

## Key Takeaways

- Always create a feature branch before making changes.
- Commit changes before pushing.
- A Pull Request compares two remote branches.
- Without a remote branch, a Pull Request cannot be created.
- If you don't have permission to push to the original repository, use a fork.
