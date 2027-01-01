# Winc JSON & YAML Plugin

Community plugin for [Winc](https://github.com/DEEIX-AI/Winc) that adds JSON, JSONC and YAML language servers with JSON Schema validation, formatting, completion and hover.

The plugin lives in [`plugins/json-yaml`](plugins/json-yaml/README.md). It is a community plugin and is not part of the official `DEEIX-AI/winc-plugins` repository.

## Requirements

Node.js and npm are required. Install both language servers with:

```sh
npm install -g vscode-langservers-extracted yaml-language-server
```

See the [plugin README](plugins/json-yaml/README.md) for configuration details and [简体中文](plugins/json-yaml/README.zh-CN.md) for the Chinese translation.

## Checks

```sh
python3 -B scripts/validate.py
python3 -B -m unittest discover -s tests
```
# Screenshots

![alt text](image-2.png)
----
![alt text](image.png)
