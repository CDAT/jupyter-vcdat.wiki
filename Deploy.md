This version is a **BETA RELEASE**. The official version will be released at a later date.

To install VCDAT 2.0 on your own computer or a local network, you need to run our [install_script](https://github.com/CDAT/jupyter-vcdat/blob/next/install_script.sh). See our [README file.](https://github.com/CDAT/jupyter-vcdat/blob/next/README.md)

Then to launch VCDAT 2.0 run:
```
jupyter-lab
```

For a system-wide deployment use:

```
jupyterhub --Spawner.cmd="['jupyter-labhub']" --port 8888
```

And then point your browser to:

http://localhost:8888
