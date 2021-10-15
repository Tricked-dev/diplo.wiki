---
title: Config file
description: Diplo config file settings
---

# Diplo config file options

```json
{
  "load_env": "boolean",
  "import_map": "boolean",
  "name": "string",
  "scripts": "Object of strings",
  "dependencies": "Object of strings",
  "watcher": {
    "directory": "string",
    "clear": "string"
  }
}
```

- [Diplo config file options](#diplo-config-file-options)
  - [Load_env](#load_env)
  - [Import_map](#import_map)
  - [Name](#name)
  - [Scripts](#scripts)
  - [Dependencies](#dependencies)
  - [Watcher](#watcher)

## Load_env

load env uses the rust dotenv package to load the .env variables in the current directory.

## Import_map

Diplo will automatically create a `.diplo` directory with a `import_map.json` file inside diplo will also append `--import-map=.diplo/import_map.json` to deno run making the import map automatically load.

the `import_map.json` is generated from to dependencies specified in the `diplo.json`.

- https://deno.land/manual/npm_nodejs/import_maps
- https://deno.land/manual/linking_to_external_code/import_maps

## Name

Name of the project this is not necessary

## Scripts

[Script](Creating_Scripts.md)

## Dependencies

[Dependencies](Working_With_Depencies.md)

## Watcher

Configuration options for the --watch feature in diplo

- **Clear**, Clears the screen on every restart
