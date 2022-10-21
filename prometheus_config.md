# Prometheus Configuration

As a convenience to those using or wanting to use Prometheus on OpenShift to collect QotD metrics and generate alerts, we have included the OpenShift assets for doing so in the `resources/prometheus` (thanks Ricardo) folder. For deploying such assets to your OpenShift cluster, we assume you will use an OpenShift cluster administrator userID. Otherwise, you'll need to take additional steps for monitoring and collecting QotD metrics (doing so using a **non** administrative userID is beyond the scope of this document). Also, we assume you are using OpenShift version that supports monitoring of user-defined projects (for more details see [Enabling monitoring for user-defined projects](https://docs.openshift.com/container-platform/4.6/monitoring/enabling-monitoring-for-user-defined-projects.html) -- the commands below were tested on OpenShift v4.10.18).

1. First navigate to the `resources/prometheus` folder on your local workstation.

1. Using the OpenShift CLI, create the `cluster-monitoring-config` `ConfigMap` object in the `openshift-monitoring` project:

    ```shell
    oc apply -f cluster-monitoring-config.yaml
    ```

1. Wait for all pods in the `openshift-user-workload-monitoring` project to come up:

    ```shell
    oc get pods -n openshift-user-workload-monitoring
    ```

    ```shell
    NAME                                   READY   STATUS    RESTARTS   AGE
    prometheus-operator-8665f65566-g9mwx   2/2     Running   0          7d4h
    prometheus-user-workload-0             4/4     Running   1          7d4h
    prometheus-user-workload-1             4/4     Running   1          7d4h
    thanos-ruler-user-workload-0           3/3     Running   0          7d4h
    thanos-ruler-user-workload-1           3/3     Running   0          7d4h
    ```

1. Create a `ServiceMonitor` instance for QotD.

    ```shell
    oc apply -f service-monitor.yaml
    ```

1. Deploy the the alerting rules.

    ```shell
    oc apply -f rules_author.yml -f rules_image.yml -f rules_rating.yml -f rules_web.yml -f rules_quote.yml
    ```

1. Once all steps above are completed, wait about a minute or so and then validate that Prometheus metrics from QotD are scraped as expected by going to your OpenShift console and navigating to the `Observe` -> `Metrics` view. On the `Metrics` panel, execute the `nodejs_heap_size_used_bytes{container="qotd-image"}` query to gather the `nodejs_heap_size_used_bytes` metric from the container named `qotd-image`:

    ![ocp monitoring 1](./images/ocp-monitoring-1.png "OCP monitoring 1")

## Creating the alerts receiver

After executing the above steps and validating that the Prometheus alerts from QotD are visible on your Openshift console, the next step is to define a receiver for these alerts. In our case, the final receiver is the AI Manager console which will be accessible through it's configured webhook.

1. In the administrator perspective of your Openshift console, navigate to `Administration` > `Cluster Settings` > `Configuration` > `Alertmanager` where you will be defining the alert receivers. Now as a pre-requisite step, click on the `Edit` button and change the `Group by` field to `alertname` while retaining the other fields. Once you execute this step, the fields will look like in the picture below.

    ![alert group by](./images/alerts-group-by.png "alert group by")

1. Next, go to the `YAML` view of the Alertmanager and add the following lines under `global`.

    ```
    http_config:
        tls_config:
        insecure_skip_verify: true
    ```

    Your YAML file will now look like in the picture below.

    ![alertmanager yaml](./images/alertmanager-yaml.png "alertmanager yaml")

Before we connect to the webhook probe configured with AI Manager, we will test the flow of alerts to the [webhook site](https://webhook.site/) which is a free to use website that can be used to test, inspect, and automate incoming HTTP requests using an instantly generated unique URL. Before we proceed, ensure you have access to the cluster as a user with the `cluster-admin` role.

### Creating a receiver for the webhook-site

1. Next click on the `Create Receiver` button to create a new receiver for your alerts. In the Create Receiver form, enter the `Receiver Name` as `webhook-site` and choose `Webhook` as the `Receiver Type` from the list. To find the webhook URL, go to the [webhook site](https://webhook.site/) and copy your unique URL. This is the URL you will be using to send the alerts to and hence paste the URL you copied into the `URL` box of the Create Receiver form.

    ![alert_receiver](./images/alert_receiver.png "alert_receiver")

1. Finally, under `Routing labels` enter `namespace` as the `name`, and `qotd` as the `value` to define your label. Click on the `Create` button to create your receiver.

1. Once you create the webhook-site receiver, delete the `Critical` and `Watchdog` receivers since we will not be using them.

1. To generate alerts and test the connection to the webhook site, navigate to your `Quote of the Day App Anomaly Generator`, and click on the second option which is the `Image service cert expires, Author service unable to connect to ratings` option and press the `Start` button as shown in the picture below.

    ![qotd_anomaly_generator](./images/qotd_anomaly_generator.png "qotd_anomaly_generator")

1. While the anomalies are being generated, on your Openshift console navigate to `Observe` > `Alerting` and under the `Alerts` tab, switch the filters on for `Firing` and `User`. After around 2 minutes you will be able to see the two user-generated alerts in the firing status as shown below.

    ![firing-alerts](./images/firing-alerts.png "firing-alerts")

1. After you see the alerts being fired on your Openshift console, navigate to the webhook-site and you should be able to see the two alerts generated there as shown in the picture below.

    ![webhook-site](./images/webhook-site.png "webhook-site")

Once you have confirmed that the alerts are visible on the webhook-site, you can proceed to create another receiver and this time, to connect to the webhook probe that is configured with AI Manager.

### Creating a receiver for the webhook probe configured with AI Manager

1. Follow the steps in [Creating a receiver for the webhook-site](#creating-a-receiver-for-the-webhook-site) section, but in the `URL` box of the Create Receiver form, enter the route of your webhook URL instead of the webhook-site URL. To learn more on how to get your webhook route URL, you can read the first step of the [Verify Generic Webhook probe configuration](<https://pages.github.ibm.com/up-and-running/watson-aiops/3.5 PoC Cookbooks/Generic-Webhook-Probe-Setup/#verify-generic-webhook-probe-configuration>) document.

**Congratulations! You have successfully created the webhook probe receiver.**
