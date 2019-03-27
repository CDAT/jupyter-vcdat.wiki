This version is a **BETA RELEASE**. The official version will be released at a later date.

To install VCDAT 2.0 on your own computer or a local network, you need to run our install_script included in the [README file.](https://github.com/CDAT/jupyter-vcdat/blob/next/README.md)

Then to launch your JupyterLab instance run:
```
jupyter-lab
```

For a system-wide deployment use:

```
jupyterhub --Spawner.cmd="['jupyter-labhub']" --port 8888
```
