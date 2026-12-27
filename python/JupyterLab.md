# JupyterLab — Quick Notes

## 1. What is JupyterLab?

**JupyterLab** is a web-based environment used to write and execute Python code, create Jupyter notebooks, visualize data, and perform machine learning and data analysis.

* **Notebook:** An interactive document containing code, output, text, and visualizations.
* **Kernel:** The process that executes code inside a notebook.
* **Jupyter Server:** Runs in the background and provides access to JupyterLab through a web browser.
* **Configuration file:** Stores server settings such as port, IP address, and notebook directory.

## 2. JupyterLab Configuration File

**File location:** `/root/code/jupyter_lab_config.py`

```python
c.ServerApp.ip = '0.0.0.0'
c.ServerApp.port = 8888
c.ServerApp.root_dir = '/root/notebooks/'
```

| Setting                | Purpose                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| `c.ServerApp.ip`       | Specifies the IP address on which the server listens. `0.0.0.0` allows listening on all IPv4 interfaces. |
| `c.ServerApp.port`     | Specifies the port number; here, `8888`.                                                                 |
| `c.ServerApp.root_dir` | Specifies the directory JupyterLab uses as its notebook root.                                            |

Create the notebook directory if it doesn't exist:

```bash
mkdir -p /root/notebooks/
```

## 3. Start JupyterLab with the Configuration

Use the JupyterLab executable from the virtual environment:

```bash
/root/code/ml-env/bin/jupyter lab --config /root/code/jupyter_lab_config.py --allow-root
```

**Remember:**

* `jupyter lab` — starts JupyterLab.
* `--config` — specifies the configuration file.
* `--allow-root` — allows JupyterLab to run as root.

Access the interface at:

`http://<server-ip>:8888/lab`

Use `http://127.0.0.1:8888/lab` when accessing it locally.

**Security note:** Running as root is discouraged. The server should have authentication enabled before being exposed to an untrusted network.

## 4. Basic Commands to Remember

| Command                      | Purpose                                             |
| ---------------------------- | --------------------------------------------------- |
| `jupyter --version`          | Displays Jupyter component versions.                |
| `jupyter lab --version`      | Displays the JupyterLab version.                    |
| `jupyter lab --help`         | Displays available startup options.                 |
| `jupyter server list`        | Lists running Jupyter servers.                      |
| `jupyter kernelspec list`    | Lists installed notebook kernels.                   |
| `ss -lntp \| grep ':8888'`   | Checks whether a process is listening on port 8888. |
| `ps aux \| grep '[j]upyter'` | Checks for Jupyter processes.                       |
| `mkdir -p /root/notebooks/`  | Creates the notebook directory if needed.           |

### Stop the Server

Press `Ctrl+C` in the terminal running JupyterLab and confirm shutdown if prompted.

### Start JupyterLab Without a Configuration File

```bash
/root/code/ml-env/bin/jupyter lab --allow-root
```

This uses the default settings and any applicable configuration discovered by Jupyter; it does not explicitly load `/root/code/jupyter_lab_config.py`.

## 5. Basic Notebook Shortcuts

| Shortcut        | Action                                          |
| --------------- | ----------------------------------------------- |
| `Shift + Enter` | Run the current cell and move to the next cell. |
| `Ctrl + Enter`  | Run the current cell without moving.            |
| `Esc`           | Enter command mode.                             |
| `Enter`         | Enter edit mode.                                |
| `A`             | Insert a cell above in command mode.            |
| `B`             | Insert a cell below in command mode.            |
| `D`, `D`        | Delete the selected cell in command mode.       |
| `M`             | Change the selected cell to Markdown.           |
| `Y`             | Change the selected cell to Code.               |
| `Ctrl + S`      | Save the notebook.                              |

## Quick Revision

**JupyterLab = Web interface + Notebook + Kernel**

* Configuration file: `/root/code/jupyter_lab_config.py`
* Notebook directory: `/root/notebooks/`
* Port: `8888`
* Bind address: `0.0.0.0`
* Startup command: `jupyter lab --config <config-file> --allow-root`
* Stop command: `Ctrl+C`
