# Info
first of all, there are two types of config files you can use, one is a json file, and the other one one is a yaml file.
both should be name to `samp-node`. i.e: `samp-node.json` or `samp-node.yml`

## keys and values
| key          |       type       | value                                                                                                                                                                                                      |
|--------------|:----------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `entry_file` |      string      | file name or path to your main JS file, where everything starts                                                                                                                                            |
| `log_level`  |      integer     |  log level number, 1: ERROR, 2: WARNING, 3: DEBUG, 4: INFO. the higher you set, the more logs you'll see. i.e: log_level = 3, you'll see debug, warning, error logs, but not logs at info level which is 4. |
| `node_flags` | array of strings |  flags you want to pass to node/nodejs, right now internals like inspector or profilers won't work. but user defined flags will, like using `esm` module and passing `-r esm` flags                        |

NOTE: since yaml doesn't care about type of values, you clearly don't need to specify the type like in json, no need to use double quotations (" ") for strings.

# Config file structure
I'll just post examples:

### json config file:
```json
{
    "entry_file": "index.js",
    "log_level": 4,
    "node_flags": [
        "-r",
        "esm"
    ]
}
```

## yaml config file:
```yml
plugin:
  entry_file: index.js
  log_level: 4
  node_flags:
    - -r
    - esm
```