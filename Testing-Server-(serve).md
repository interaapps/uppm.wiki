We are using the built in php -S testserver!

```bash
php uppm serve
```

#### Configurating
`INFO` Every option is optionial!


| Option          | Default               |
| --------------- |---------------------- |
| directory       | ./ (project directory) |
| routerfile      | none                  |
| host            | 0.0.0.0 (localhost)   |
| port            | 8000                  |

```json
{
    "name": "uppm",
    ...
    "serve": {
        "directory": "public", 
        "routerFile": "index.php",
        "host": "0.0.0.0",
        "port": 8000 
    }
}
```

`routerFile` Redirects every request to the file. It's useful for routing!