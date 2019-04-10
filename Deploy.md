This version is a **BETA RELEASE**. The official version will be released at a later date.

# From Docker

Install docker on your system

run:

```
docker run -p 8081:8081  -p 8888:8888 -it  cdoutrix/vcdat:latest jupyter-lab
```

Look in the output for the token value, for example:

```
Serving notebooks from local directory: /home/jovyan
0 active kernels
The Jupyter Notebook is running at:
http://(55161a793285 or 127.0.0.1):8888/?token=20bbbe820ddf95d0e269cbec61e131ead96e3ea3020db8c2
```
or

```
To access the notebook, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/nbserver-6-open.html
Or copy and paste one of these URLs:
        http://(1134c04418bd or 127.0.0.1):8888/?token=b0614dec17c932e46e28f300beec61fd49c87ecd103f1cdf
```

Point your browser to:

http://localhost:8888/?token=20bbbe820ddf95d0e269cbec61e131ead96e3ea3020db8c2

Make sure to match the token value

To access your local files simply mount them in the docker command line:

```
docker run -p 8081:8081  -p 8888:8888 -v $PWD:/my_data -it  cdoutrix/vcdat:latest jupyter-lab
```

This will mount your current directory into /my_data on the container


# From sources

To install VCDAT 2.0 on your own computer or a local network, you need to run our [install_script](https://github.com/CDAT/jupyter-vcdat/blob/next/install_script.sh). See our [README file.](https://github.com/CDAT/jupyter-vcdat/blob/next/README.md)

## Launch VCDAT 2.0 on your computer

Run

```
jupyter lab
```

This should launch a web page which displays the JupyterLab interface. If this does not occur, look at the message that is displayed, copy the URL in the message and paste it into your browser.

## For a system-wide deployment

Use:

```
jupyterhub --Spawner.cmd="['jupyter-labhub']" --port 8888
```

And then point your browser to:

http://localhost:8888

# Using kubernetes

Setup `kubernetes` and `helm` following steps [from this page](https://z2jh.jupyter.org/en/latest/index.html)

We provide an example of [config.yaml](https://raw.githubusercontent.com/CDAT/jupyter-vcdat/master/kube/config.yaml)

On a mac after installing docker edge version (or doing a factory reset of docker) I enable kubernetes and run

```
curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get | bash
kubectl --namespace kube-system create serviceaccount tiller
kubectl create clusterrolebinding tiller --clusterrole cluster-admin --serviceaccount=kube-system:tiller
helm init --service-account tiller --wait
kubectl patch deployment tiller-deploy --namespace=kube-system --type=json --patch='[{"op": "add", "path": "/spec/template/spec/containers/0/command", "value": ["/tiller", "--listen=localhost:44134"]}]'
helm repo add jupyterhub https://jupyterhub.github.io/helm-chart/
helm repo update
# Suggested values: advanced users of Kubernetes and Helm should feel
# free to use different values.
RELEASE=jhub
NAMESPACE=jhub

helm upgrade --install $RELEASE jupyterhub/jupyterhub \
  --namespace $NAMESPACE  \
  --version=0.8.2 \
  --values kube/config.yaml
```
Then wait for
```
kubectl get pod --namespace jhub
```
to show something like this:
```
NAME                     READY   STATUS    RESTARTS   AGE
hub-5f9d768d8d-7zpvv     1/1     Running   0          2m58s
proxy-86dd4bd45c-q9pqg   1/1     Running   0          3m1s
```

On my mac the result of:
```
kubectl get service --namespace jhub
```
seems to always point to `localhost`

```
NAME           TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
hub            ClusterIP      10.98.59.251     <none>        8081/TCP                     6m5s
proxy-api      ClusterIP      10.99.32.208     <none>        8001/TCP                     6m5s
proxy-public   LoadBalancer   10.102.182.171   localhost     80:30720/TCP,443:30990/TCP   6m5s
```

At this point simply point your browser to:
http://localhost/
