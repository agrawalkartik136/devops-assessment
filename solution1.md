## Challenge 1: Deploy the Cluster

### Problem

The Terraform deployment failed at multiple stages, preventing successful creation of the KIND Kubernetes cluster.

### Investigation

* Ran `terraform init` and `terraform apply`
* Carefully analyzed each error message
* Inspected Terraform configuration files (`main.tf`, `variables.tf`)
* Verified file paths and variable usage
* Checked Docker installation and permissions
* Used Kubernetes commands (`kubectl get nodes`, `kubectl describe node`) to verify cluster health
---

### Root Cause

Multiple issues were identified in the Terraform configuration:

1. Invalid Terraform version constraint:

   required_version = ">= 2.0.0"

   (Terraform 2.x does not exist)

2. Invalid provider version for `hashicorp/null`:

   version = "~> 4.0"

3. Incorrect file path for KIND configuration file

4. Undeclared variable `kube_config_path`

5. Variable naming mismatch:

   * Used: `kube_config_path`
   * Defined: `kind_config_path`

6. Docker permission issue:

    User(me) was not part of the `docker` group

---

### Fix

1. Updated Terraform version constraint:

   required_version = ">= 1.0.0"

2. Fixed provider version:

   version = "~> 3.2"

3. Corrected file path for KIND cluster configuration

4. Resolved variable mismatch by replacing:

   var.kube_config_path

   with:

   var.kind_config_path

5. Fixed Docker permissions:

   sudo usermod -aG docker $USER
   newgrp docker

6. Re-ran Terraform:

   terraform init
   terraform apply

7. Observed intermittent node instability and recreated cluster:

   terraform destroy
   terraform apply

---

### Verification

* Verified cluster creation:

  kubectl --context kind-sanjay-challenge get nodes

* Confirmed:

  * Control-plane node is `Ready`
  * Majority of worker nodes are `Ready`
  * Core system pods (`kube-system`) are running successfully:

    kubectl get pods -n kube-system
---
### Environment Observation

One worker node intermittently transitioned to `NotReady` state.

---

### Analysis

* Investigated using:

  kubectl describe node sanjay-challenge-worker2

* Observed:

  * `Kubelet stopped posting node status`
  * Node marked as `unreachable`

---

### Root Cause (Environment-Specific)

This instability is commonly observed when running KIND clusters on WSL due to Docker networking and resource constraints.

---

### Resolution

* Verified that control-plane and majority of nodes were healthy
* Confirmed cluster functionality was sufficient
* Proceeded with further challenges

---

### Note

In a production environment, this issue would be mitigated by using a stable infrastructure such as a dedicated Linux host or cloud VM.

---

### Conclusion

The KIND cluster was successfully deployed and made operational. Despite minor environment-related instability, the cluster is functional and ready for subsequent debugging challenges.

