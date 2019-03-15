# Using VCDAT on your machine

Follow instructions on [Home Page](https://github.com/CDAT/jupyter-vcdat)

# Using VCDAT at NERSC

Log onto cori

Create a file named `.override-jupyter` in your HOME directory

In this file simply add this:
```
exec /global/common/software/uvcdat/miniconda3/envs/jupyter-vcdat/bin/jupyter-labhub "$@"
```

Now go to:

https://jupyter-stage.nersc.gov/hub/home

Login , select cori and you are all setup.

Note: You might need to ask to be added to the `uvcdat` group.

# Using VCDAT on ACME1

Log into acme 1 via:

```
ssh -L 8888:acme1.llnl.gov:8888 acme1.llnl.gov
```

point your browser to:
http://localhost:8888

If it seems to hang or nothing happens sometimes going to:
http://localhost:8888/hub/home
And selecting "My Server" seems to help
