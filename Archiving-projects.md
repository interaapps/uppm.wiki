You can build the project into a `zip` file!

```bash
php uppm archive
```

#### Configuration
Every setting is optional
```json
{
    "name": "uppm",
    "version": "1.0",
    ...

    "archive": {
        "output": "test.zip",
        "src": "src",
        "ignore": [
            ".gitignore",
            ".idea",
            ".git"
        ]
    }
}
```
`Tip` You can ignore files and directories. Directories will be recursivly ignored