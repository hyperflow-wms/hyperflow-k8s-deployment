# HyperFlow deployment on Kubernetes
## Getting started - run a sample workflow
To quickly run a small [Montage workflow](https://github.com/hyperflow-wms/montage2-workflow) on your local machine using Hyperflow, do the following steps:
- Install [kind](https://kind.sigs.k8s.io/) and [Helm](https://helm.sh/)
- Create a small kind cluster using provided configuration: 
```
kind create cluster --config local/kind-config-3n.yaml
```
- Jump to section [Install resources](#install-resources)

## Architecture

<img src="https://github.com/hyperflow-wms/hyperflow-k8s-deployment/blob/master/hyperflow-k8s-arch.png" width="600">

## Preparing the workflow
### Workflow graph
You need to provide the workflow graph as HyperFlow `workflow.json` file. This file needs to be uploaded to the working directory in the HyperFlow engine container (default location: `/work_dir`) before running the workflow. However, there are *workflow data containers* and *workflow packages* that already contain `workflow.json`, so you don't have to do anything if you use them (see below). 


### Workflow function
To run workflows in a Kubernetes cluster, workflow tasks in `workflow.json` must use the `k8sCommand` function. It is recommended to use variable in `workflow.json` as follows:

```
function: {{function}}
```
The value of the `{{function}}` variable can be set via `HF_VAR_function=k8sCommand` environment variable. This is automatically done in `hyperflow-engine-deployment.yml`. 

### Configuration of Docker images
To run a workflow, you need to provide the following Docker images:
* *Worker image*: contains workflow software and HyperFlow [job executor](https://github.com/hyperflow-wms/hyperflow-job-executor). This image can be set via the `HF_VAR_WORKER_CONTAINER` environment variable in `hyperflow-engine-deployment.yml`. See *Job template configuration* for an alternative way.  
* *Data image*: contains workflow data which is copied to a shared NFS volume which is the working directory where jobs are run (default `/work_dir`). This image is set in the `workflow-data` container in `nfs-server.yml`. You don't need it if you use a workflow package (see below).

 
#### Preparing container images
You can find examples of Dockerfiles for worker and data containers in workflow repositories: [Montage](https://github.com/hyperflow-wms/montage-workflow), [Montage2](https://github.com/hyperflow-wms/montage2-workflow), [Soykb](https://github.com/hyperflow-wms/soykb-workflow). You can prepare your data containers and generate workflow graphs using workflow generators provided in some workflow repositories. 

#### Choosing the input: data image or workflow package
The input of a run comes from a data image or from a *workflow package*. A package is a folder, for example in git, with `workflow.json`, small files that the tasks read, and a description that lists the input images with their web addresses. The engine's command [`hflow fetch`](https://github.com/hyperflow-wms/hyperflow#fetching-a-workflow-package) gets the package and downloads the images. There are [ready-made packages](https://github.com/hyperflow-wms/montage2-workflow#ready-made-packages) for Montage. Two values of the `hyperflow-run` chart select the source:

| `hyperflow-nfs-data.enabled` | `hyperflow-engine.inputData.dataset` | Result |
|---|---|---|
| `true` (default) | empty (default) | the data image is copied to the volume |
| `false` | address of a package | the package and its images are fetched to the volume |
| `true` | address of a package | `helm install` and `helm upgrade` stop with an error |
| `false` | empty | nothing is copied; put the input on the volume by hand, for example with `kubectl cp` (see below) |

The address of a ready-made package has the form `https://raw.githubusercontent.com/hyperflow-wms/montage2-workflow/<commit>/workflows/<name>`. It has to contain a commit or a tag, because the content of a branch can change. The package and its images must be readable without a key. For example, these values fetch a Montage workflow of 757 tasks:
```yaml
hyperflow-nfs-data:
  enabled: false
hyperflow-engine:
  inputData:
    dataset: https://raw.githubusercontent.com/hyperflow-wms/montage2-workflow/e3ce3c94e50bad8a31e0cbab0ec9cb2aeae419fd/workflows/rho-oph-2mass-0.1deg
```

* Switch the data image off with `hyperflow-nfs-data.enabled`. The line `wf-input-data-from-docker` at the top of the chart's `values.yaml` has no effect from another values file or with `--set`.
* The engine waits for a package. The init container `fetch-dataset` of the engine pod runs `hflow fetch`, and the engine starts only when all files are there. A downloaded file is checked only if the description has its checksum; images from the DSS archive have none. Kubernetes repeats a failed fetch, which then gets only what is missing; `kubectl logs deployment/hyperflow-engine -c fetch-dataset` shows the error. The engine image must be v1.14.0 or later; earlier versions cannot fetch a package.
* The engine does not wait for a data image. The Job `nfs-data` copies it while the engine starts, so run the workflow only after that Job has completed.
* To change from a data image to a package, to another package or to a new version of a package, use an empty volume or another `folder` (see below). With worker pools, only an empty volume works. To go back to a data image, use an empty volume, because the Job `nfs-data` copies to the top folder of the volume. `hflow fetch` does not update a package that is there. It stops with an error and changes nothing if the folder holds a package with another description, or a `workflow.json` without a description, such as from a data image. It stops for an edited `workflow.json` only if the description has its checksum, as in the ready-made packages; otherwise it keeps the file without an error. If the folder already holds the complete package, the images are not downloaded again.
* To run a package of your own, for example one generated on a laptop, copy it with `kubectl cp <package folder> <engine pod>:/work_dir/my-workflow -c hyperflow`. Then run `hflow fetch /work_dir/my-workflow` in the engine container before you run the workflow there. Use a new name for the target folder: if it exists, `kubectl cp` puts the package into a subfolder of it.

To use one package for several runs, set `hyperflow-engine.inputData.folder`, for example to `input`. The package is then fetched to `/work_dir/input`, and you start each run by hand in its own copy of that folder:
```
kubectl exec deployment/hyperflow-engine -c hyperflow -- sh -c \
  'mkdir /work_dir/run1 && cp -r /work_dir/input/. /work_dir/run1/ && cd /work_dir/run1 && hflow run workflow.json'
```
[Worker pools](docs/worker-pools.md) work only in `/work_dir` itself, so a run in a subfolder starts all its tasks as Kubernetes Jobs. To use worker pools, leave `folder` empty and run the workflow in `/work_dir`.


#### Ready-to-use images

[Montage](https://github.com/hyperflow-wms/montage-workflow)
* Worker container: `hyperflowwms/montage-worker`
* Data containers: `matplinta/montage-workflow-data:degree0.25` (very small, good for testing)

[Montage2](https://github.com/hyperflow-wms/montage2-workflow)
* Worker container: `hyperflowwms/montage2-worker`
* Data containers: `hyperflowwms/montage2-workflow-data:montage2-2mass-025-latest` (small, 619 jobs), `matplinta/montage2-workflow-data:degree1.0` (large, 4846 jobs), `hyperflowwms/montage2-workflow-data:montage2-2mass-3.0-latest` (very large, 16444 jobs), `hyperflowwms/montage2-workflow-data:montage2-dss-3.0-latest` (very large, 31768 jobs)

[Soykb](https://github.com/hyperflow-wms/soykb-workflow)
* Worker container: `hyperflowwms/soykb-worker` 
* Data containers: `hyperflowwms/soykb-workflow-data:hyperflow-soykb-example-f6f69d6ca3ebd9fe2458804b59b4ef71` (small, 53 jobs)


### Job template configuration
Workflow tasks are run as Kubernetes Jobs specified by `job-template.yml`, a file which is currently defined as config-map `cm.yml`. The job template contains parameters whose values are set by variables `${var}`, for example:
  * `containerName`: Docker container image to be used to run the task (globally configured through `HF_VAR_WORKER_CONTAINER` variable in `hyperflow-engine-deployment.yml`)
  * `cpuRequest`: CPU [resource request](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers) for this job (default value: `0.5`)
  * `memRequest`: Memory [resource request](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers) for this job (default value: `50Mi`)
  * `volumePath`: path to the working directory where input data for the job is provided (default value: `/work_dir`)

These variables have default values, but you can override them follows:

* By providing `workflow.config.jobvars.json` file, e.g.
```
{
  "containerName": "myWorkerContainer"
}
```
* Some parameters can be set in workflow task definitions (`context.executor`) in `workflow.json`. This allows for per-task configuration of some variables:
  * `image`: sets `containerName` for the task
  * `cpuRequest`: sets `cpuRequest` for the task 
  * `memRequest`: sets `memRequest` for the task
  
Note that all job variables have default values which will be used if not overridden.  

  
## Running the workflow

### Prerequisites

There are several details you should know before installing Hyperflow on your cluster:

#### Rights of the HyperFlow pods
The engine runs under a service account of its own, `hyperflow-engine`. The account has two rights, both only in the namespace of the release:
* to create Jobs, which run the workflow tasks;
* to list and watch Pods, which the engine does when its admission controller is on (`HF_VAR_ADMISSION_CONTROLLER=1`).

The `hyperflow-engine` chart creates the account, its Role and its RoleBinding. The charts give no rights to the other Pods of a workflow run, such as Redis and the workflow tasks.

Anyone who can create Jobs in a namespace can start a Pod there under any service account of that namespace, so with `hyperflow-ops` and its worker pools in the same namespace as the engine, also under the accounts of KEDA and Prometheus.

If a workflow creates its Jobs in another namespace (job variable `k8sNamespace`), the engine needs the right to create Jobs there. It needs the right to list and watch Pods only where the admission controller watches them, which is the namespace and cluster of the first Job that the engine creates (see [two clusters](#configuration-of-two-kubernetes-clusters)). The chart gives no rights in another namespace: create a Role and a RoleBinding for the account there by hand.

The [worker pool](docs/worker-pools.md) operator has an account and roles of its own, which the `hyperflow-worker-pool-operator` chart creates. According to its source code, these rights are enough, except on a cluster with the admission plugin `OwnerReferencesPermissionEnforcement` (off by default in Kubernetes, on by default in OpenShift): there the operator also needs `update` on `workerpools/finalizers`, which the chart does not give. This has not been tried on a cluster: the operator has not been run without a cluster-wide binding that gives every service account full rights.

#### Node labels
HyperFlow Kubernetes resources use the following [`node selectors`](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodeselector):
* `hyperflow-wms/nodepool: hfmaster` for all HyperFlow master components (Hyperflow engine deployment, Redis server, NFS server)
* `hyperflow-wms/nodepool: hfworker` for workflow job Pods

Consequently, it is recommended to set up two pools of nodes in your cluster:
* A *master* pool: 1 node with label `hyperflow-wms/nodepool: hfmaster` -- for master components.
* A *worker* pool: any number of nodes with label `hyperflow-wms/nodepool: hfworker` -- for workflow jobs. 
This way jobs won't interfere with workflow runtime components.

<!--If you don't want to use labels, you can use values from `minikube` directory that don't use selectors.-->


### Install resources
Hyperflow provides two key Helm charts:
- `hyperflow-ops` - to install key infrastructure services in a cluster. This should be done *once*. 
- `hyperflow-run` - to run a workflow

To run a sample workflow on a clean Kubernetes cluster, you should do the following:
- Rebuild the vendored local subcharts — do this after **any** edit under `charts/` (see [Local subcharts and stale vendored archives](#local-subcharts-and-stale-vendored-archives))
```
./sync-chart-deps.sh
```
- Install the `hyperflow-ops` chart 
```
helm upgrade --dependency-update -i hf-ops hyperflow-ops
```
- Install the `hyperflow-run` chart (prefarably in a separate namespace)
```
helm upgrade --dependency-update -i hf-run-montage hyperflow-run
```

#### Local subcharts and stale vendored archives

Several umbrella charts (`hyperflow-ops`, `hyperflow-run`,
`hyperflow-dataset-stager`) pull sibling charts in via `file://` dependencies.
Helm vendors those into `charts/<umbrella>/charts/<sub>-<ver>.tgz`, which are
gitignored build artifacts.

> **`--dependency-update` does not refresh them.** That flag updates
> dependencies *only if they are missing*, so an existing-but-stale archive is
> silently reused: you edit `charts/hyperflow-engine/...`, deploy, and get the
> **old** template — no warning, no error.

Repackaging a `file://` subchart from source needs an explicit
`helm dependency build <chart>` (or `update`). Running one before every install
is the whole fix; `sync-chart-deps.sh` just does it for every umbrella chart at
once and adds a guard for when you forget:

```bash
./sync-chart-deps.sh           # rebuild vendored subcharts from source
./sync-chart-deps.sh --check   # exit 1 if any is stale (CI / pre-deploy guard)
```

Prefer `build` over `update`: `build` resolves from `Chart.lock`, while `update`
re-resolves the **remote** version ranges — which this repo pins with wildcards
(`kube-prometheus-stack 68.*.*`, `keda 2.16.*`, `rabbitmq 15.2.*`, …) — so
`update` can silently bump a third-party chart under you. The script uses
`build`, falling back to `update` only when no lock file exists.

A fresh clone is always correct (no archives yet); it is long-lived working
copies that rot. When in doubt, run `./sync-chart-deps.sh --check`.
- Once all pods are up and running or completed, you can manually run the workflow as follows:
```
kubectl exec -it <hyperflow-engine-pod> sh
cd /work_dir
hflow run .
```

To run a different workflow, change two container images in two lines on top of the `hyperflow-run/charts/values.yaml` file:
* Worker image: `wf-worker-image: &wf-worker-image hyperflowwms/montage2-worker:je-1.3.2`
* Data image: `wf-input-data-image: &wf-data-image hyperflowwms/montage2-workflow-data:montage2-2mass-3.0-latest`

`helm upgrade` fails if it changes the data image of an installed release, because Kubernetes does not allow changes to the Job `nfs-data`, not even after it has finished. This also happens when a newer version of the chart has another default data image. Uninstall the release or delete that Job first, and use an empty volume.

### Upgrading an installed release
Every release installed with an earlier version of the `hyperflow-engine` chart has a ClusterRoleBinding, `serviceaccounts-cluster-admin-<release>`. While one of these bindings exists, every service account of the cluster is a cluster administrator. To upgrade such a release:
- Rebuild the subchart archives first with `./sync-chart-deps.sh`. An old archive of the engine chart still has the binding.
- If the data image changes, also through a new default (see above), the upgrade fails at the Job `nfs-data`. Either keep the installed image (`hyperflow-nfs-data.workflow.image`), or delete the Job before the upgrade. In the second case the new Job copies its data over the files on the volume. To delete the Job:
```
kubectl delete job nfs-data -n <namespace>
```
- Upgrade when no workflow is running, because the upgrade replaces the engine Pod. Helm deletes the binding last, so a failed upgrade can leave it in place.
- Image pull secrets and annotations (for example for a cloud identity) of the account `default` do not reach the new engine Pod. Add them to its account, `hyperflow-engine`, after the upgrade. Then delete the Pod, so that a new one starts with them.

Once the binding is gone, other programs that relied on it fail with "forbidden" errors and need a role of their own.

First upgrade every such release, because each upgrade deletes its own binding. Then list the bindings that are left. This needs the right to list ClusterRoleBindings:
```
kubectl get clusterrolebindings -o wide | grep 'ClusterRole/cluster-admin ' | grep -E 'system:serviceaccounts([, ]|$)'
```
Delete each one with `kubectl delete clusterrolebinding <name>`. A binding can be left because:
- You created it by hand, as an earlier version of this README said (`serviceaccounts-cluster-admin`). With [two clusters](#configuration-of-two-kubernetes-clusters), check the public cluster too. Before you delete it there, create the Role and the RoleBinding from that section, and the second pair if the admission controller is on.
- Its release no longer exists, for example because its namespace was deleted.
- The Helm user had no right to delete it. The upgrade succeeds all the same, and Helm reports this only with `--debug`.
- `helm rollback` to an earlier revision created it again. Upgrade that release again instead.
- The old `hyperflow-standalone-autoscaler` chart is installed (`serviceaccounts-autoscaler-cluster-admin`). Uninstall its release instead: `helm uninstall <release> -n <namespace>`.

### Advanced: autoscalable worker pools
Besides the default one-Kubernetes-Job-per-task execution model, HyperFlow supports an autoscalable **worker pools** model (KEDA-driven, queue-length-based scaling) for the most numerous task types. See [docs/worker-pools.md](docs/worker-pools.md) for how it works and how to run it.

### Cleanup
Always first delete `hyperlow-run` release(s), before deleting `hyperflow-ops` (otherwise you may get Pods stuck in `Terminating` state). For example:
```
helm delete hf-run-montage
```
Then, after all resources (including PV and PVC) have been terminated:
```
helm delete hf-ops
```
You can see installed Helm releases using
```
helm list
```


### Helm charts (obsolete)
All provided Helm charts are as follows:
```
helm upgrade -i nfs-server-provisioner charts/nfs-ganesha-server-and-external-provisioner/charts/nfs-server-provisioner --values values/cluster/nfs-server-provisioner.yml
helm upgrade -i nfs-pv charts/nfs-volume --values values/cluster/nfs-volume.yaml
helm upgrade -i redis charts/redis --values values/cluster/redis.yml
helm upgrade -i hyperflow-nfs-data charts/hyperflow-nfs-data --values values/cluster/hyperflow-nfs-data.yaml
helm upgrade -i hyperflow-engine charts/hyperflow-engine --values values/cluster/hyperflow-engine.yaml
```
To enable tracing with OpenTelemetry, install the following:
```
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm install jaeger jaegertracing/jaeger  --version 0.66.1  --values values/cluster/jaeger-values.yaml
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm upgrade -i my-opentelemetry-collector open-telemetry/opentelemetry-collector -f values/cluster/collector-values.yml --version 0.45.2
```

The `hyperflow-nfs-data` Helm Chart populates the NFS volume with initial data of small Montage2 workflow.
To change this, configure the chart by setting `workflow.image` property in file `values/cluster/hyperflow-nfs-data.yaml`.
You can use images described in [Ready-to-use images section](#ready-to-use-images).


## Using Google Kubernetes Engine

Here are additional steps you need to do in order to run HyperFlow on the Google Kubernetes Engine.

### Configure `gcloud` and create Kubernetes cluster

- Install the `gcloud` client as described [here](https://cloud.google.com/sdk/install).
- If needed, [create a new project](https://cloud.google.com/resource-manager/docs/creating-managing-projects) using the Google cloud console.
- Create the Kubernetes cluster with the following command (fill in the `project id`):
```
gcloud container clusters create --project=<your project id> --zone=europe-west2-a --num-nodes=4 --cluster-version=1.15.8-gke.2 --machine-type=n1-standard-2 my-k8s-cluster
```
- [Install `kubectl`](https://kubernetes.io/docs/tasks/tools/install-kubectl/) and configure `kubeconfig` to access your GKE cluster [following these instructions](https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl#generate_kubeconfig_entry).

### Resize the cluster

To minimize cost, you can delete the cluster when not used (e.g. from the console). However, it may be more convenient to just spin it down to 0 as follows:

```
gcloud container clusters resize my-k8s-cluster --node-pool default-pool --num-nodes=0
```
This command can also be used to resize the cluster to the desired number of nodes.


## Processing logs
After the workflow has finished, you can process its logs by starting the following Kubernetes job:
```
helm upgrade --install parser charts/parser --values values/cluster/parser.yml
```
This will create a number of `jsonl` (JSON lines format) files in directory `/work_dir/parsed/<workflow_dir>`. The structure of these files is documented [here](https://github.com/hyperflow-wms/log-parser). 

## Visualization of workflow execution trace
To generate a visualization of the workflow execution, first you need to generate the processed logs (see above), then run this Kubernetes job:
```
helm upgrade --install viz-trace charts/viz-trace --values values/cluster/viz-trace.yaml
```
This generates a `png` file in each `/work_dir/parsed/<workflow_dir>` directory.

## Configuration of two kubernetes clusters
To run workflow on two kubernetes clusters, you can set them up on aws using [eksctl](https://eksctl.io/) command.
```
eksctl create cluster -f cloud/aws-private.yaml
eksctl create cluster -f cloud/aws-public.yaml
```
To avoid exposing services with a public ip address, you can set up [VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) 
according to this [guide](https://blog.couchbase.com/kubernetes-vpc-peering/).

- Then, in private cluster install redis as follows:
```
helm upgrade -i redis bitnami/redis --values values/cluster/redis-cloud.yaml
```

- Set up [juicefs object storage](https://juicefs.com/docs/community/how_to_setup_object_storage/) in
`values/cluster/juicefs.yaml` file with one of available storage options and set up corresponding node labels followed by:
```
helm upgrade -i juicefs-csi-driver juicefs-csi-driver/juicefs-csi-driver --values values/cluster/juicefs.yaml -n kube-system
helm upgrade -i juicefs-pv charts/juicefs-pv --values values/cluster/juicefs-pv.yaml
helm upgrade -i hyperflow-engine charts/hyperflow-engine --values values/cluster/hyperflow-engine.yaml
```
In order to get access to the public cluster from private cluster you can use [script](https://github.com/gravitational/teleport/blob/master/examples/gke-auth/get-kubeconfig.sh)
to generate kubeconfig which can be used in private cluster.
- Then, in public cluster run the following commands:
```
helm upgrade -i juicefs-csi-driver juicefs-csi-driver/juicefs-csi-driver --values values/cluster/juicefs.yaml -n kube-system
helm upgrade -i juicefs-pv charts/juicefs-pv --values values/cluster/juicefs-pv.yaml
```
- Still in the public cluster, allow the account in the generated kubeconfig to create Jobs:
```
kubectl create role hyperflow-engine --verb=create --resource=jobs.batch -n <job namespace>
kubectl create rolebinding hyperflow-engine --role=hyperflow-engine --serviceaccount=<account namespace>:<account> -n <job namespace>
```
`<job namespace>` is the namespace in the public cluster where the engine creates the Jobs. It must exist there. It has the same name as the engine's namespace in the private cluster (the chart sets `HF_VAR_NAMESPACE` to it), unless the job variable `k8sNamespace` names another one. `<account>` and `<account namespace>` are the service account in the kubeconfig and the namespace of that account.

- If the engine's admission controller is on (`HF_VAR_ADMISSION_CONTROLLER=1`), also allow this account to list and watch Pods:
```
kubectl create role hyperflow-engine-pods --verb=list,watch --resource=pods -n <job namespace>
kubectl create rolebinding hyperflow-engine-pods --role=hyperflow-engine-pods --serviceaccount=<account namespace>:<account> -n <job namespace>
```
The engine lists and watches Pods in the cluster and namespace of the first Job that it creates. If that is the public cluster and the account does not have these rights, the engine creates no Job.

Next, you can use [hflow-tools](https://github.com/hyperflow-wms/hflow-tools#hflow-metis) to partition a workflow.


## (Deprecated) Configuring bare-metal Kubernetes installation 
To properly configure a bare-metal Kubernetes installation (e.g. [minikube](https://kubernetes.io/docs/tasks/tools/install-minikube)) for a HyperFlow+nfs deployment, you need to do the following steps (commands for Ubuntu 18.04).

### Install packages
```
apt install nfs-kernel-server
apt install dnsmasq
```

### Configure NFS service resolution
The `nfs` service is not properly resolved in the cluster because the resolution goes through the host DNS. You can fix this quickly by changing `nfs-server.default` to the IP address (`kubectl get services`) in the `pv-pvc.yml` file. Alternatively, you can configure the name resolution using `dnsmasq` as follows: 

- Add the following to `/etc/dnsmasq.conf`: 
```
server=/cluster.local/10.96.0.10
server=8.8.8.8
listen-address=127.0.0.1
```
- Run this to add an entry to `/etc/hosts`:
```
echo "127.0.1.1 $HOSTNAME" >> /etc/hosts 
```
- Add these lines to `/etc/resolv.conf`:
```
search svc.cluster.local
options ndots:5 timeout:1
```
