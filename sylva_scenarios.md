# Test Scenarios

This section outlines the specific configurations used for the CI scenarios based on RKE2 and Kubeadm.

At a high level, these tests validate the successful deployment of both management and workload clusters using RKE2 and Kubeadm within an OpenNebula environment. The deployments utilize [CAPONE](https://github.com/OpenNebula/cluster-api-provider-opennebula), the Cluster API implementation for OpenNebula.

At a high level, the tests validate the successful deployment of both management and workload clusters on OpenNebula using [CAPONE](https://github.com/OpenNebula/cluster-api-provider-opennebula), the Cluster API provider for OpenNebula. These scenarios ensure not only that clusters are provisioned correctly with RKE2 and Kubeadm, but also that they meet the basic operational and functional requirements defined by the Sylva project.

Both RKE2 and Kubeadm use CAPONE as the infrastructure provider. For bootstrapping, Kubeadm relies on CABPK, while RKE2 uses CABPR.

## Configuration Details

The configuration files for the CI test scenarios are organized under the `scenario/deploy` directory, with separate subdirectories for RKE2 and Kubeadm deployments. Each follows an identical structure, containing:

* **mgmt/my-\<provider>-capone**: Configuration for the management cluster.
* **wkld/my-\<provider>-capone**: Configuration for the workload cluster.
* A Bash script (run.sh), responsible for executing the entire test scenario.


### Management Cluster

The management cluster configuration includes the following key components:

* **Kustomization file**: References base `sylva-core` manifests and merges configurations.
* **Secret file**: Includes OpenNebula API access credentials.
* **Values file**: Specifies cluster settings, images, templates, resource specifications, and enabled units. The cluster is composed of one control plane node and two worker nodes.

The following units are enabled, as they are required for the tests: `capone`, `longhorn-crd`, `longhorn`, `longhorn-engine-image-cleanup`, and `longhorn-instance-manager-cleanup`. All other units are explicitly disabled.

### Workload Cluster

The workload cluster setup is largely identical to the management cluster, with the main differences residing in the values.yaml file. Unlike the management cluster, it is not necessary to explicitly define a list of enabled units here.

This cluster also consists of one control plane node and two worker nodes.

### Running tests

Finally, the run script is invoked to prepare and execute the test environment setup.
All scripts called during this process are located in the [sylva-core repository](https://gitlab.com/sylva-projects/sylva-core).

The bootstrap script prepares the management cluster by validating the sylva-units values, installing the corresponding units, triggering reconciliation, and waiting for all units to be ready.

Similarly, the apply-workload-cluster script installs the sylva-units for the workload cluster, triggers reconciliation, and waits for the units to be ready.

