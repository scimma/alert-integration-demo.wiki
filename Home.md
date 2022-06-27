# Alert integration prototype infrastructure

We will deploy our prototype on the Antares at NCSA Kubernetes cluster (`cluster-antares`).

Members of the development team will control the deployment via [the ArgoCD web interface](https://antares.ncsa.illinois.edu/argo-cd). [Members of the GitLab.com group `antares-at-ncsa`](https://gitlab.com/groups/antares-at-ncsa/-/group_members) may login via the **SSO Login** button followed by the **Log in with GitLab** button (not CIRCUSES).

All protoype deployment components are defined in the deployment repo at https://github.com/scimma/alert-integration-demo. More specifically, the ArgoCD "root app" for this project is defined in https://github.com/scimma/alert-integration-demo/tree/main/apps/scimma and it is this ArgoCD Application definition that can be viewed at https://antares.ncsa.illinois.edu/argo-cd/applications/scimma.

The TOM and the broker are defined in their own Helm charts under `/charts/tom` and `/charts/broker` in the deployment repo. Both chart releases are controlled by the ArgoCD Application manifests under `/apps/scimma/templates`.

# Running the demo

1. Scale all deployments to zero to destroy all running containers.

    ```bash
    kubectl scale -n scimma-broker-demo deployment broker-demo-classifier --replicas=0
    kubectl scale -n scimma-broker-demo deployment broker-demo-source-data-ingest --replicas=0
    kubectl scale -n scimma-broker-demo deployment broker-demo-broker-alert-publisher --replicas=0

    # The source data publisher is as Job instead of a Deployment because it only needs to publish the data
    # to the hop topic once to simulate a real observatory alert stream
    kubectl delete -n scimma-broker-demo job broker-demo-source-data-publisher 
    kubectl delete -n scimma-broker-demo pod -l app=broker-demo-source-data-publisher 

    # Restarting the broker-db deletes the existing database and it is recreated from scratch
    kubectl scale -n scimma-broker-demo statefulset broker-db --replicas=0

    ```

2. Sync ArgoCD app to restart demo services.

3. Watch container logs.

    ```bash
    # Watch the container logs
    while true; do kubectl logs -n scimma-broker-demo -l app=broker-demo-source-data-publisher -f ; echo ; sleep 2; done;
    while true; do kubectl logs -n scimma-broker-demo -l app=broker-demo-source-data-ingest -f ; echo ; sleep 2; done;
    while true; do kubectl logs -n scimma-broker-demo -l app=broker-demo-classifier -f ; echo ; sleep 2; done;
    while true; do kubectl logs -n scimma-broker-demo -l app=broker-demo-broker-alert-publisher -f ; echo ; sleep 2; done;
    while true; do kubectl logs -n scimma-broker-demo broker-db-0 -f ; echo ; sleep 2; done;

    # Optionally watch the database tables grow
    kubectl exec -n scimma-broker-demo -it broker-db-0 -- bash
    while true; do mysql -u$MARIADB_USER -p$MARIADB_PASSWORD $MARIADB_DATABASE -e 'select * from results ORDER BY id DESC LIMIT 5;' ; echo ; sleep 2; done;
    kubectl exec -n scimma-broker-demo -it broker-db-0 -- bash
    while true; do mysql -u$MARIADB_USER -p$MARIADB_PASSWORD $MARIADB_DATABASE -e 'select * from photometry ORDER BY id DESC LIMIT 5;' ; echo ; sleep 2; done;

    ```
