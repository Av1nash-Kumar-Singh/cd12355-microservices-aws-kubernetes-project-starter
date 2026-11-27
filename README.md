# Coworking Space Analytics API

The analytics API answers two questions about coworking visits: how many check-ins happened on each date, and how often did each user visit? I deployed the supplied Python application to Amazon EKS and verified both reports against a PostgreSQL database seeded with 1,000 users and 2,500 tokens.

## How the service runs

The `coworking` LoadBalancer accepts HTTP requests on port `5153`, and the API reaches PostgreSQL inside the cluster at `postgresql-service:5432`. The `coworking-config` ConfigMap holds the database connection settings, while the API and PostgreSQL both read their password from the `coworking-db-secret` Secret.

For a fresh deployment, substitute a generated password into `deployments/db-secret.yaml.template` when creating the Secret, then apply the PostgreSQL storage, Deployment, and Service manifests from `deployments/`. Once PostgreSQL is ready, load the numbered scripts in `db/` into `mydatabase` in order: create the tables, seed the users, then seed the tokens. The lab uses a node-local volume, so the data survives a pod restart on the same worker but can be lost when that worker is replaced.

## Release a change

A push to `main` triggers the `coworking-analytics-build` project through a GitHub webhook. CodeBuild uses [buildspec.yaml](buildspec.yaml) and the [Dockerfile](analytics/Dockerfile) to build the image and push it to the private ECR repository configured in `ECR_REPOSITORY_URI`. The last number in the image tag comes from the CodeBuild run: build 1 produced `1.0.1`, the version deployed for this project.

To release a new version, confirm its tag in ECR and commit the full image URI to [analytics-deployment.yaml](deployments/analytics-deployment.yaml). From the updated checkout, with `kubectl` connected to the target cluster, apply that manifest and wait for the rollout:

```bash
kubectl apply -f deployments/analytics-deployment.yaml
kubectl rollout status deployment/coworking
```

To roll back, restore the previous image URI in the manifest and run the same two commands.

## Verify the release

Both report endpoints returned HTTP 200 through the load balancer during testing:

```bash
host=$(kubectl get svc coworking -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -fsS "http://$host:5153/api/reports/daily_usage"
curl -fsS "http://$host:5153/api/reports/user_visits"
```

Fluent Bit forwards application logs to `/aws/containerinsights/my-cluster/application` in CloudWatch, where the coworking pod’s log stream shows repeated HTTP 200 responses for `/health_check` and `/readiness_check`.

[View the seven build, deployment, and logging screenshots](screenshots/)

## Resource sizing and cost

- **Pod resources.** The API and PostgreSQL each request 100m CPU and 128Mi of memory, with limits of 500m CPU and 256Mi of memory.
- **Worker choice.** A single `t3.small` handled this lab’s report queries and log forwarding. For a busier deployment, I would measure query latency and memory use during peak traffic before choosing a larger worker.
- **Cost control.** After saving the submission evidence, remove the LoadBalancer service and delete the lab cluster to avoid idle charges. Set a retention period for CloudWatch logs and keep the ECR image versions needed for rollback.
