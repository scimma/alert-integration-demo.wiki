# Alert integration prototype infrastructure

We will deploy our prototype on the Antares at NCSA Kubernetes cluster (`cluster-antares`). 

Members of the development team will control the deployment via [the ArgoCD web interface](https://antares.ncsa.illinois.edu/argo-cd). [Members of the GitLab.com group `antares-at-ncsa`](https://gitlab.com/groups/antares-at-ncsa/-/group_members) may login via the **SSO Login** button followed by the **Log in with GitLab** button (not CIRCUSES).

All protoype deployment components will be defined in the deployment repo at https://github.com/scimma/alert-integration-demo. More specifically, the ArgoCD "root app" for this project is defined in https://github.com/scimma/alert-integration-demo/tree/main/apps/scimma and it is this ArgoCD Application definition that can be viewed at https://antares.ncsa.illinois.edu/argo-cd/applications/scimma. 

Components like the broker will be defined in their own Helm chart for example under `/charts/broker` in the deployment repo, and it will have a corresponding ArgoCD Application manifest under `/apps/scimma/templates`.

# Meeting notes

## 2022/05/25 Meeting notes

### Proposal for broker architecture

Three deployments all running the same image but different commands to execute separate scripts within the image; two for subscribing/publishing from/to hopskotch and one to poll the database for new alerts and run filters to generate derived alerts and dump them in the database.

![image](https://user-images.githubusercontent.com/56734137/170085979-9701be1b-b57c-4000-a275-5a45eb6f98a5.png)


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

## 2022/05/25 Meeting notes
* Notes about the `deep_broker` image
    - elcid.py: loads the ML model, and produces predictions
    - utils.py: Utilities for opening skymaps etc
    - GW170817_ingest.py: (TBD:Will open a connection to topic X in the diagram above, and) publish to Photometry table in, say, 0.1s.
    - run_filter.py: Wrapper around the main functionality in elcid.py, and write to Results table
    - create_ingestion_table.py: Create "Photometry" table which is 2 column - time and values
    - create_results_table.py: Create "Results" table which is also 2 column - time and values
    - publish_alert.py: Poll Results table and publish to topic Y
