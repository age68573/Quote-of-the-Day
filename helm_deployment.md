# QotD Deployment with Helm 3

A helm 3 chart has been prepared to deploy the app to a single kubernetes cluster. If the target cluster is not OpenShift (the default) then the UI services (main app, load generator and anomaly generator) can use NodePorts to provide access to external clients.

It is assumed that [Helm 3](https://v3.helm.sh/) is already installed on the workstation.

## Install Helm Chart

Add the QotD chart to the local repository. By default the latest version of the chart is used.  

```bash
helm repo add qotd https://gitlab.com/api/v4/projects/26143345/packages/helm/stable

helm repo update

```

The currently published versions of this chart are found here: [QotD Package Registry](https://gitlab.com/quote-of-the-day/quote-of-the-day/-/packages).

| Chart version  |  QotD app version |
|----------------|-------------------|
| 1.0.0          |  3.1.0            |
| 2.0.0          |  4.0.0            |

With the helm chart added locally, you are ready install into an OpenShift cluster or Generic Kubernetes cluster.

## OpenShift 3.x/4.x Installation

### Project Creation

Before installing with Helm, you must create the namespaces and set the security contexts to allow root access (a current requirement for the database and Selenium based load generator).  The default namespaces for the chart are `qotd` and `qotd-load`.

```bash
oc new-project qotd
oc adm policy add-scc-to-user anyuid -z default

oc new-project qotd-load
oc adm policy add-scc-to-user anyuid -z default

```

### Chart Install

For OpenShift deployments all the services have exposed routes (this makes it easier for the load and anomaly generator to connect from a separate project). Therefore you need to set the base `apps` host URL while installing the chart.  For example if the OCP cluster `apps` base URL is `apps.mycluster.com` then you can install the chart with:

```bash
helm install qotd qotd/qotd --set host=apps.mycluster.com 

```

In this example the first `qotd` is the name of the release on the target cluster, and the `qotd/qotd` is the name and namespace of the chart in the local repository.  The namespace on the target cluster is specified with the `-n` argument.

QotD has been instrumented for Instana.  If you expect Instana will be collecting information, then you should enable the integration with the following flag:

```bash
helm install qotd qotd/qotd \
    --set host=apps.mycluster.com \
    --set enableInstana=true

```

If the Instana server is configured for QotD as a Web Application, you must pass in the reporting URL, JavaScript URL, and the Instana key as provided by the Web Application definition in the Instana server.

```bash
helm install qotd qotd/qotd \
    --set host=apps.mycluster.com \
    --set instanaReportingUrl=http://instana-server.example.com:2999/ \
    --set instanaEnumMinJsUrl=http://instana-server.example.com:2999/eum.min.js \
    --set instanaKey=8nGj0E7iT6C2ZmVkP7UfgQ \
    --set enableInstana=true

```

The default projects for the application and load/anomaly generators are `qotd` and `qotd-load` respectively.  These can be changes with the `appNamespace` and `loadNamespace` helm variables (notice the relase name is `qotd2` this is just in case you still have a release called `qotd` created with the above examples).  For example:

```bash
helm install qotd2 qotd/qotd \
    --set host=apps.mycluster.com \
    --set appNamespace=qotd2 \
    --set loadNamespace=load2 

```

You can add a "branding string" to the user interfaces with the `branding` helm variable.

```bash
helm install qotd2 qotd/qotd \
    --set host=apps.mycluster.com \
    --set appNamespace=qotd2 \
    --set loadNamespace=load2 \
    --set branding="QotD - 2 Instance"

```


## Kubernetes NodePort Installation

### Project Creation

Before installing with Helm, you must create the namespaces and set the security contexts to allow root access (a current requirement for the database and Selenium based load generator).  The default namespaces for the chart are `qotd` and `qotd-load`.

```bash
kubectl create namespace qotd
kubectl create namespace qotd-load

# optionally set the default namespace to qotd
kubectl config set-context --current --namespace=qotd

```

### Chart Install

For Generic Kubernetes deployments the three UI services; main app, load and anomaly generators must use a NodePort service.  The chart makes some assumptions on the allocated port numbers, that should be verified after deployment.

To install first use `kubectl` to log into the kubernetes cluster.  The `-n` argument is the namespace on the target cluster to begin the install with.

```bash
helm install qotd qotd/qotd  --set useNodePort=true -n qotd 
 
```

QotD has been instrumented for Instana.  If you expect Instana will be collecting information, then you should enable the integration with the following flag:

```bash
helm install qotd qotd/qotd \
    -n qotd \
    --set useNodePort=true \
    --set enableInstana=true

```

If the Instana server is configured for QotD as a Web Application, you must pass in the reporting URL, JavaScript URL, and the Instana key as provided by the Web Application definition in the Instana server.

```bash
helm install qotd qotd/qotd \
    -n qotd \
    --set useNodePort=true \
    --set instanaReportingUrl=http://instana-server.example.com:2999/ \
    --set instanaEnumMinJsUrl=http://instana-server.example.com:2999/eum.min.js \
    --set instanaKey=8nGj0E7iT6C2ZmVkP7UfgQ \
    --set enableInstana=true

```

The default projects for the application and load/anomaly generators are `qotd` and `qotd-load` respectively.  These can be changes with the `appNamespace` and `loadNamespace` helm variables.  For example:

```bash
helm install qotd qotd/qotd \
    -n qotd2 \
    --set useNodePort=true \
    --set appNamespace=qotd2 \
    --set loadNamespace=load2 

```

You can add a "branding string" to the user interfaces with the `branding` helm variable.

```bash
helm install qotd qotd/qotd \
    -n qotd2 \
    --set useNodePort=true \
    --set appNamespace=qotd2 \
    --set loadNamespace=load2 
    --set branding="QotD - 2 Instance"

```
