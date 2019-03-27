This version is a **BETA RELEASE**. The official version will be released at a later date.

To install VCDAT 2.0 on your own computer or a local network, you need to run our [install_script](https://github.com/CDAT/jupyter-vcdat/blob/next/install_script.sh). See our [README file.](https://github.com/CDAT/jupyter-vcdat/blob/next/README.md)

# launch VCDAT 2.0 on your computer

Run

```
jupyter-lab
```

This should bring a web page with the lab on it. If not look at the message and copy/paste the URL

# For a system-wide deployment

Use:

```
jupyterhub --Spawner.cmd="['jupyter-labhub']" --port 8888
```

And then point your browser to:

http://localhost:8888
