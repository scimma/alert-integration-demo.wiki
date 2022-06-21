# Alert integration prototype infrastructure

We will deploy our prototype on the Antares at NCSA Kubernetes cluster (`cluster-antares`). 

Members of the development team will control the deployment via [the ArgoCD web interface](https://antares.ncsa.illinois.edu/argo-cd). [Members of the GitLab.com group `antares-at-ncsa`](https://gitlab.com/groups/antares-at-ncsa/-/group_members) may login via the **SSO Login** button followed by the **Log in with GitLab** button (not CIRCUSES).

All protoype deployment components will be defined in the deployment repo at https://github.com/scimma/alert-integration-demo. More specifically, the ArgoCD "root app" for this project is defined in https://github.com/scimma/alert-integration-demo/tree/main/apps/scimma and it is this ArgoCD Application definition that can be viewed at https://antares.ncsa.illinois.edu/argo-cd/applications/scimma. 

Components like the broker will be defined in their own Helm chart for example under `/charts/broker` in the deployment repo, and it will have a corresponding ArgoCD Application manifest under `/apps/scimma/templates`.

# Meeting notes

## 2022/06/21 Meeting notes

Deep will create the three scripts driving the additional three Deployments needed for the demo as shown in the block diagram:

1. Source data publisher to hopskotch alert topic
1. Source alert topic subscriber that populates photometry database table
1. Derived alert topic publisher that polls the results table in the database and publishes to a second hopskotch topic that will be queried by the TOM

Andrew will construct the broker Helm chart in the interest of time. The Hopskotch credentials will remain the same; Deep will create the new topic in the same `circuses-demo` channel that Andrew and Deep both have permissions for, allowing us to grant the existing deployed hopskotch credentials permissions on the new topics without generating new credentials.

## 2022/05/31 Meeting notes

Felipe and Andrew reviewed [the current state of the TOM](https://github.com/scimma/alert-integration-demo/commit/f2b398b79e50fa7e2af32cd3e2859f0d4964153f) to discuss how to build the alert broker module for the demo. The current module is [from the tutorial module](https://tom-toolkit.readthedocs.io/en/latest/brokers/create_broker.html). We can use this simple model as a basis for our demo. Here's the idea:

- In the [Alert query creation form](https://antares.ncsa.illinois.edu/tom/alerts/query/create/?broker=Alerts%20Integration%20Demo) we can replace `Target name` with something like `Classifier threshold` where we specify a classifier confidence percentage threshold for generating Targets.
- When the query is Run manually, [the `fetch_alerts()` function](https://github.com/scimma/alert-integration-demo/blob/f2b398b79e50fa7e2af32cd3e2859f0d4964153f/src/tom/alerts_demo/alerts_demo/broker.py#L18) will use the `hop.client` to consume messages in the derived alerts topic published by our broker. These messages will be parsed and those with confidence values surpassing the threshold will be shown in the results list so that the user can save them as Targets.
- During the demo, the broker will be publishing these alerts in real-time every few seconds. We can show how subsequent runs of the TOM alerts query will collect new alerts.
- In practice, we will probably need a topic message index entered as part of the Query definition that specifies the last message index in the Hop topic so that we can see new alerts being identified in real time as we re-run the classifier for the demo on the test input data.

## 2022/05/25 Meeting notes

### Discussion about broker architecture

Updated the broker architecture diagram after discussion about how to proceed. Now there are two diagrams: one for the intermediate broker that does not interact with Hopskotch, and a second one for the full demo.

![broker_diagram](https://github.com/scimma/alert-integration-demo/blob/eda50de416a0cf25027d6dc46e1588bd6be4c41a/docs/broker.drawio.png)

- Notes about the `deep_broker` image
  - elcid.py: loads the ML model, and produces predictions
  - utils.py: Utilities for opening skymaps etc
  - GW170817_ingest.py: (TBD:Will open a connection to topic X in the diagram above, and) publish to Photometry table in, say, 0.1s.
  - run_filter.py: Wrapper around the main functionality in elcid.py, and write to Results table
  - create_ingestion_table.py: Create "Photometry" table which is 2 column - time and values
  - create_results_table.py: Create "Results" table which is also 2 column - time and values
  - publish_alert.py: Poll Results table and publish to topic Y


## 2022/05/17 Meeting notes

### Notes

* Deep demonstrated his working Docker container for the broker.
* We discussed a plan to split the functionality into three components (likely three separate k8s Deployments):
  * Alert consumer - Hop client that consumes one or more Hopskotch topics and is responsible for storing in the SQL database.
  * Alert processor - Deep's alert processing algorithm will poll the database for new alerts and process them, generating derived alerts that it will store in the database.
  * Alert producer - Hop client that reads derived alerts and publishes them via Hopskotch to a dedicated Hopskotch topic that ultimately the TOM will consume.

### Tasks

* [ ] Andrew will help Deep construct a Docker Compose environment to develop these additional components. This environment will translate fairly directly into a Helm chart.
* [ ] Deep will copy the SQL database integration pattern found for example in the [SPT3G API server](https://gitlab.com/spt3g/kubernetes/-/blob/main/src/spt-api-server/src/dbconnector.py) source code.
* [ ] Felipe will start drafting a Helm chart for the broker.
