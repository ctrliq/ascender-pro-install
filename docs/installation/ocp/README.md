# Ascender Installation and Updating on OpenShift Container Platform (OCP)

The Ascender installer is a script that makes it relatively easy to install the Ascender Automation
Platform on Kubernetes platforms of multiple flavors. The installer is being expanded to new
Kubernetes platforms as users/contributors allow. If you have specific needs for a platform not yet
supported, please submit an issue to this Github repository.

## Table of Contents

- [General Prerequisites](#general-prerequisites)
- [OCP-specific Prerequisites](#ocp-specific-prerequisites)
- [Install Instructions](#install-instructions)
- [Namespace-only installs](#namespace-only-installs)

## General Prerequisites

If you have not done so already, be sure to follow the general prerequisites found in the
[Ascender-Install main README](../../README.md#general-prerequisites).

## OCP-specific Prerequisites

- Operating System Requirements:
  - The installer can run from any system with network access to your OCP cluster
  - Operating System
    - If the OS family is Enterprise Linux (Rocky, Fedora, Alma, RHEL, or CentOS) then the major version must be 8 or 9.
    - If the OS family is Ubuntu/Debian then the major version must be 24
- Minimal System Requirements for the OCP cluster:
  - CPUs: 2
  - Memory: 8GB (if installing both Ascender and Ledger)
  - 20GB of free disk (for Ascender and Ledger Volumes)
- These instructions require an existing OCP cluster with proper authentication configured
  - The installer will not set up OCP for you - you must have an existing, accessible cluster
  - Ensure you have administrative access to the cluster via `oc` or `kubectl` commands
- SSL Certificate and TLS Configuration
  - OpenShift Container Platform handles SSL/TLS termination through Routes
  - If you set `k8s_lb_protocol` to `http`, the installer will configure OCP Routes to use edge
    termination, where OpenShift handles the SSL certificate automatically.  Typically, you will need to specify your ASCENDER_HOSTNAME to something like ascender.apps.mycluster.mydomain.com
  - If you set `k8s_lb_protocol` to `https`, you need to provide an SSL
    Certificate file and a Private Key file. While these can be self-signed certificates, it is
    a good practice to use a trusted certificate, issued by a Certificate Authority.
  - Once you have a Certificate and Private Key file, make sure they are present on the Ascender
    installing server, and specify their locations in the config file with the variables
    `tls_crt_path` and `tls_key_path`, respectively. The installer will parse these files for their
    content, and use the content to create a Kubernetes TLS Secret for HTTPS enablement.
- Security Context Constraints (SCC)
  - The installer binds the `anyuid` SCC to the `ascender-app` service account with a
    cluster-scoped `ClusterRoleBinding`. The `privileged` SCC is not requested for Ascender.
    Ledger's install still binds both `privileged` and `anyuid` to its own service account
    (used by its web, parser, scheduler and MCP pods). Ledger's PostgreSQL pod does not use that
    account and runs under `restricted-v2`.
  - `anyuid` is needed for jobs, not for the Ascender pods: the job pods that the task pod creates
    take their SCC from that service account, and without `anyuid` they get a random UID that
    cannot write to `/runner` in the execution environment image, so jobs fail with `Failed to
    extract private data directory on worker`.
  - Installs made with an earlier version of the installer also have a
    `privileged-scc-ascender-app-binding` binding, and `redis_capabilities` set in their Ascender
    custom resource. Re-running this installer sets `redis_capabilities: []`, which makes the
    operator restart the web and task pods once. The operator does this after the installer
    returns, so it can take a minute or more: watch `oc -n <namespace> get pods` until the new
    pods are Ready. Then delete the binding to drop `privileged`:

    ```text
    $ oc delete clusterrolebinding privileged-scc-ascender-app-binding
    ```

    Delete the binding only after that restart: while the old `redis_capabilities` is still in the
    custom resource, new pods are rejected without `privileged`.

## Install and Upgrade Instructions

### Obtain the sources

You can use the `git` command to clone the ascender-install repository or you can download the
zipped archive. (Install `git` with `sudo yum -y install git` if it is not already present.)

```text
$ git clone https://github.com/ctrliq/ascender-install.git
```

This will create a directory named `ascender-install` in your present working directory (PWD).

We will refer to this directory as the \<ASCENDER-INSTALL-SOURCE\> in the remainder of these
instructions.

### Set the configuration variables for an OCP Install

Change directories into the newly created `ascender-install` and run the `config_vars.sh` script.

```text
$ cd ascender-install

$ ./config_vars.sh
```

The script will take you through a series of questions, that will populate the variables file
required to install Ascender. This variables file will be located at `./custom.config.yml`.

You can edit this file manually if you want to change variables before (re)installing Ascender.

**Important:** When configuring for OCP:
- Set `k8s_platform` to `ocp`
- Ensure your `kubeconfig` file is properly configured to access your OCP cluster

### Run the setup script

Run `./setup.sh` from top level directory in this repository. The setup must run as a user with
Administrative or `sudo` privileges. To begin the setup process, type:

```text
$ sudo ./setup.sh
```

Once the setup is completed successfully, you should see a final output similar to:

```text
[snip...]
PLAY RECAP *************************************************************************************************************************
localhost                  : ok=72   changed=27   unreachable=0    failed=0    skipped=4    rescued=0    ignored=0

ASCENDER SUCCESSFULLY SETUP
```

### Connecting to Ascender Web UI

In OpenShift Container Platform, Ascender is accessed through OCP Routes using the hostnames you
specified during configuration.

You can access the Ascender web interface by navigating to the `ASCENDER_HOSTNAME` value you
configured in your `custom.config.yml` file. For example, if you set `ASCENDER_HOSTNAME` to
`ascender.example.com`, you would access Ascender at:

[https://ascender.example.com](https://ascender.example.com)

If you also installed Ledger, access it using the `LEDGER_HOSTNAME` value from your configuration.

The default username is "admin" and the corresponding password is stored in
`<ASCENDER-INSTALL-SOURCE>/default.config.yml` under the `ASCENDER_ADMIN_PASSWORD` variable.

### Uninstall

After running `setup.sh`, `tmp_dir` (by default `{{ playbook_dir}}/../ascender_install_artifacts`)
will contain timestamped kubernetes manifests for:

- `ascender-deployment-{{ k8s_platform }}.yml`
- `ledger_deployment_{{ k8s_platform }}.yaml` (if you installed Ledger)
- `kustomization.yml`

Remove the timestamp from the filename and then run the following
commands from within `tmp_dir`:

```text
$ kubectl delete -f ascender-deployment-{{ k8s_platform }}.yml

$ kubectl delete -f ledger_deployment_{{ k8s_platform }}.yaml # optional if you have installed ledger

$ kubectl delete -k .
```

Running the Ascender deletion steps will remove all related deployments and stateful sets, however,
persistent volumes and secrets will remain. To enforce secrets also getting removed, you can use
`ascender_garbage_collect_secrets: true` in the `default.config.yml` file.

Alternatively, you can delete the entire installation by removing the namespaces specified in your
configuration:

```text
$ kubectl delete namespace <ASCENDER_NAMESPACE>

$ kubectl delete namespace <LEDGER_NAMESPACE>  # optional if you have installed ledger
```

Replace `<ASCENDER_NAMESPACE>` and `<LEDGER_NAMESPACE>` with the values you configured (default is
typically `ascender` and `ledger`).

## Namespace-only installs

Use this when you only have a namespace on the OpenShift cluster, for example because another team
administers it. Set `ocp_namespace_only: true` in `custom.config.yml`. The installer then skips
everything that needs cluster scope (creating the namespace, installing the operator and its CRDs,
binding the SCC), checks that the Ascender custom resources can be listed and that an operator
replica is available in the namespace, and runs the rest: it creates the Ascender secrets and
custom resource in your namespace, waits for the web deployment, and checks the API. It cannot see
the `anyuid` binding from step 2, so a passing check does not mean step 2 was done.

A cluster administrator does the following once. `<namespace>` is your `ASCENDER_NAMESPACE`, and
`<user>` is the person who runs the installer, who also needs the `admin` role on the project.

1. Install the operator, its CRDs and its RBAC into the namespace. `<operator-version>` is the
   installer's `ASCENDER_OPERATOR_VERSION`:

   ```text
   $ cat > kustomization.yml <<EOF
   apiVersion: kustomize.config.k8s.io/v1beta1
   kind: Kustomization
   resources:
     - github.com/ctrliq/ascender-operator/config/default?ref=<operator-version>
   images:
     - name: ghcr.io/ctrliq/ascender-operator
       newTag: <operator-version>
   namespace: <namespace>
   patches:
     - target:
         kind: ClusterRoleBinding
         name: ascender-operator-proxy-rolebinding
       patch: |-
         - op: replace
           path: /metadata/name
           value: ascender-operator-proxy-rolebinding-<namespace>
   EOF

   $ oc apply -k .

   $ oc -n <namespace> wait --for=condition=Available deployment \
       -l control-plane=controller-manager --timeout=300s
   ```

   The installer stops if no operator replica is available, so wait for the operator before the
   user runs it. Keep `name` as shown: it is the image that the operator manifests reference, so a different
   `name` matches nothing and the operator is deployed as `ghcr.io/ctrliq/ascender-operator:latest`.
   If the image comes from your own registry, add a `newName` line under `name`, for example
   `newName: registry.example.com/mirror/ascender-operator`.

   The `patches` entry gives the operator's proxy `ClusterRoleBinding` a name that includes the
   namespace. Without it, every namespace gets the same cluster-wide binding, and applying this
   step for a second namespace replaces the first namespace's service account in it, so the
   first operator loses the `tokenreviews` and `subjectaccessreviews` rights. The four
   `CustomResourceDefinition`s and the two proxy `ClusterRole`s are still shared by every
   install on the cluster, and they are identical for one operator version, so use the same
   `<operator-version>` for every namespace on a cluster.

   The overlay fetches the operator from `github.com`, so the machine that runs `oc apply -k .`
   needs access to it. A disconnected install (`k8s_offline: true`) is not covered in this mode
   and has not been tested. The offline bundle keeps the operator configuration at
   `offline/ascender-operator-<operator-version>/config`, which is where the installer copies it
   from in the default mode (`playbooks/roles/ascender_install/tasks/ascender_install_ocp.yml`),
   so an administrator would point `resources` at a local copy of that directory and mirror the
   image with `newName`.

2. Bind the `anyuid` SCC to the Ascender service account. The binding is cluster-wide, so its name
   includes the namespace: a fixed name would collide with the binding of another Ascender install
   on the same cluster.

   ```text
   $ oc create clusterrolebinding anyuid-scc-<namespace>-ascender-app-binding \
       --clusterrole=system:openshift:scc:anyuid --serviceaccount=<namespace>:ascender-app
   ```

3. Let the user manage the Ascender custom resources in the namespace. Operator 25.7.0 serves them
   in the `ascender.ansible.com` group. The `awx.ansible.com` resources are needed only to move an
   install made by an earlier operator (see "Upgrading a namespace-only install to 25.7.0" below),
   and can be left out of a new install:

   ```text
   $ oc -n <namespace> create role ascender-cr-editor --verb=get,list,watch,create,update,patch,delete \
       --resource=ascenders.ascender.ansible.com,ascenders.ascender.ansible.com/status \
       --resource=ascenderbackups.ascender.ansible.com,ascenderrestores.ascender.ansible.com \
       --resource=ascendermeshingresses.ascender.ansible.com \
       --resource=awxs.awx.ansible.com,awxbackups.awx.ansible.com,awxrestores.awx.ansible.com \
       --resource=awxmeshingresses.awx.ansible.com

   $ oc -n <namespace> create rolebinding ascender-cr-editor --role=ascender-cr-editor --user=<user>
   ```

Before the instance step the installer checks that the Ascender custom resources can be listed and
that the operator is running in the namespace, and stops with the missing step if not. It cannot
check step 2, because only an administrator can see SCC bindings. If step 2 is missing, Ascender
installs and its web interface and API work, but jobs fail with `Failed to extract private data
directory on worker`, because the job pods run without `anyuid` (see the SCC notes above).

Upgrading the operator (changing `ASCENDER_OPERATOR_VERSION`) and changing the CRDs stay
administrator steps: repeat step 1. The CRDs are shared by every namespace on the cluster, so
repeat step 1, at the same version, in every namespace that runs an Ascender operator. The
namespace user can still change and re-apply the Ascender instance.

### Upgrading a namespace-only install to 25.7.0

Operator 25.7.0 renames its own objects from `awx-operator-*` to `ascender-operator-*`, and the
installer moves an existing install from the `AWX` kind to the `Ascender` kind. In the default mode
the installer does both in one run. In this mode the administrator installs the operator, so the
upgrade takes two runs of the installer, with the administrator's steps in between. The order
matters: the existing AWX has to get the new spec before the new operator starts, or the new
operator upgrades postgres from 15 to 18 using the old spec's postgres 15 image.

1. The user sets `ASCENDER_OPERATOR_VERSION` to 25.7.0 and `k8s_cr_kind: Ascender`, and runs the
   installer. It stops the old operator, applies the new spec to the existing AWX, and then stops
   and names the administrator's steps.
2. The administrator updates the role from step 3 to the resources shown there, repeats step 1 at
   the new version, and removes the old operator's objects with the script that the installer
   carries, `playbooks/roles/ascender_install/files/awx-to-ascender/rename-operator-objects.sh`
   (`hack/rename-operator-objects.sh` in the operator repository):

   ```text
   $ rename-operator-objects.sh -n <namespace>            # lists what it would delete
   $ rename-operator-objects.sh -n <namespace> --apply
   ```

   It removes the namespace's own `awx-operator-*` objects and the namespace's old proxy binding.
   A cluster-wide `awx-operator-*` object that something else on the cluster still binds, such as
   the proxy ClusterRole of a namespace still on an earlier operator, is kept, and goes when the
   script runs for the last namespace that uses it.
3. The user runs the installer again. It waits for the operator to upgrade postgres, moves the AWX
   to the Ascender kind, and applies the Ascender instance.

Ascender is down from step 1 until the end of step 3. Leaving `k8s_cr_kind: AWX` keeps the
install on the AWX kind and skips the move, but not the rest: the same two runs and the same
administrator's steps are needed, because the AWX still needs the new spec before the new
operator upgrades its postgres, and the old operator would otherwise keep running next to the
new one.

Ledger, Proxy, Registry and Reaqt are not covered by this mode, because their OCP installs create
the namespace, which needs cluster scope (Ledger also creates other cluster-scoped objects), and
they are not tested in this mode. The installer refuses to run with `ocp_namespace_only` and any of `LEDGER_INSTALL`, `PROXY_INSTALL`,
`REGISTRY_INSTALL` or `REAQT_INSTALL` set.

In this mode `tmp_dir` has no `kustomization.yml`, so to uninstall run only the
`kubectl delete -f ascender-deployment-ocp.yml` step from the Uninstall section above. An
administrator removes the operator by deleting the namespace and that namespace's two
cluster-wide bindings:

```text
$ oc delete namespace <namespace>
$ oc delete clusterrolebinding ascender-operator-proxy-rolebinding-<namespace> \
    anyuid-scc-<namespace>-ascender-app-binding
```

Do not run `oc delete -k .` on the step 1 overlay while another namespace on the cluster still
runs Ascender: it also deletes the shared CRDs, and deleting a CRD deletes every custom resource
of that kind in the cluster.


