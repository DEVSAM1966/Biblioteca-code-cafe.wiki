## Language
All project communication, code comments, and documentation must be in English.

## Response standarization
All backend responses comes with a must-follow structure.

Successful requests:
```typescript
{
  "value": <RESPONSE VALUE>
}
```

Failed requests / errors:
```typescript
{
  "error": <ERROR MESSAGE>
}
```

## Git Workflow
Our Git workflow follows a structured branching strategy to keep the codebase organized and maintainable. Here's how it works:

1. **Create a feature branch**  
When starting a new feature or bug fix, create a new branch from `develop`.  
Branch names should be descriptive and use kebab-case, e.g., `add-user-authentication` or `fix-login-bug`.

```bash
git checkout develop
git pull origin develop
git checkout -b add-user-authentication
```

2. **Work on your feature**
Commit your changes regularly with clear commit messages. Keep commits small and focused on a single task.

```bash
git add .
git commit -m "Add JWT authentication for users"
```

3. **Merge into develop**
Once the feature is complete and tested locally, open a pull request (PR) to merge your feature branch into develop.
After code review and approval, merge the branch.

4. **Merge into main**
Periodically, after several features have been integrated and tested on develop, merge develop into main.
This keeps main stable and production-ready.

## File Naming

- We use **kebab-case** for file names: `word-word-word`.  
- Uppercase letters are **not used**.  
- Before the file extension, we indicate **what the file is** (usually based on the folder it belongs to).  

**Example:**  
A file that contains a utility function to validate emails would be named:  

```typescript
validate-email.utility.ts
```

## Tests
Testing is currently not required for this project.
