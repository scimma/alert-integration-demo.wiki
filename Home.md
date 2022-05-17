# Meeting notes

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