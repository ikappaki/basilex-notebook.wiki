# Starting and Connecting to the nREPL Server

## Start the nREPL server

The following instructions assume you are running in a virtual environment where the project is installed as an editable package. This is indicated by the environment name prefix in your command prompt, such as `<venv>` in the examples below.

- Specify a fixed port with `--port`
```shell
(<venv>) $ basilisp nrepl-server --port 9999
nREPL server started on port 9999 on host 127.0.0.1 - nrepl://127.0.0.1:9999
```

- Use a random available port
```shell
(<venv>) $ basilisp nrepl-server
nREPL server started on port 50398 on host 127.0.0.1 - nrepl://127.0.0.1:50398
```
### Connect to the nREPL Server

> [!NOTE]
> While it’s not necessary to open the project in your editor to connect to the nREPL server, doing so simplifies setup. 

Open the `basilisp.edn` file in the root of your project to enable Clojure-specific features in your editor.

Then use your Editor's Clojure nREPL commands to connect to the server.

Both [Emacs/CIDER](https://docs.cider.mx/cider/platforms/basilisp.html) and [VSCode/Calva](https://calva.io/basilisp/) offer explicit support for Basilisp.

To connect

#### CIDER (Emacs)

1. Run `M-x cider-connect-clj`
2. Select `localhost`.
3. Enter the port number from the nREPL server output.

#### Calva (VSCode)

1. Press `Ctrl-Shift-P` to open the Command Palette.
2. Select `Calva: Connect to a Running REPL Server, not in your project`>`basilisp`.
3. Enter the port number from the nREPL server output.

***

### Automatic port discovery

Alternatively, to simplify connection, configure the nREPL server to create a `.nrepl-port` file next to `basilisp.edn`. Editors can detect this file and automatically connect using the port it specifies.

- Using `--port-filepath`

```shell
(<venv>) $ basilisp nrepl-server --port-filepath <path to the project basilisp.edn folder>/.nrepl-port
nREPL server started on port 62904 on host 127.0.0.1 - nrepl://127.0.0.1:62904
```

- Starting from the project directory

If you start the server in the directory containing `basilisp.edn`, the `.nrepl-port` file will be created there automatically:

```shell
(<venv>) $ basilisp nrepl-server
nREPL server started on port 50398 on host 127.0.0.1 - nrepl://127.0.0.1:50398
```

Editor Connections with `.nrepl-port`

#### CIDER (Emacs)

1. Run `M-x cider-connect-clj`
2. Select `localhost`.
3. Select the `<project-dir>:<port number>` option.

#### Calva (VSCode)
1. Press `Ctrl-Alt-P` to open the Command Palette.
2. Select `Calva: Connect to a Running REPL Server, in your project`>`basilisp`.
3. The editor will automatically find the port using `.nrepl-port`.

The Editor should now connect seamlessly to the nREPL server.

