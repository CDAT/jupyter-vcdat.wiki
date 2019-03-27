This version is a **BETA RELEASE**. The official version will be released at a later date.

To install VCDAT 2.0 on your own computer or a local network, you need to run our [install_script](https://github.com/CDAT/jupyter-vcdat/blob/next/install_script.sh). See our [README file.](https://github.com/CDAT/jupyter-vcdat/blob/next/README.md)

# Launch VCDAT 2.0 on your computer

Run

```
jupyter-lab
```

This should launch a web page which displays the JupyterLab interface. If this does not occur, look at the message that is displayed, copy the URL in the message and paste it into your browser.

# For a system-wide deployment

Use:

```
jupyterhub --Spawner.cmd="['jupyter-labhub']" --port 8888
```

And then point your browser to:

http://localhost:8888
