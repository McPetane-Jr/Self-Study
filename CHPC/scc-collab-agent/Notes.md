
## Week 3 Cont. Integration & Cont. deployment/development:

### Summary

| Area | What was delivered | Fuction |
| --- | --- | --- |
| CI | Github Actions YAML-lint check (`ci.yaml`, `yamllint.yaml`) ||
| Prometheus | Argo CD app, chart 30.0.0, 10Gi `cinder-ssd` disk| Collects, stores, and makes metrics available for quering     e.g.) RAM usage, CPU usage, Disk usage, Network Activity etc. |
| Grafana| Argo CD app, community chart 14.5.0, sealed admin secret, Prometheus datasource| Uses Prometheus as a datasource and visualizes those metrics|
| Dashboards | 3-Git managed dashboards | (Node health, Kubernetees health, platform health)|
| |
| Wazuh & Surica | Wazuh Manager & Surica on `edge-01`. Agents on all 5 nodes, `Wazuh Indexer & dashboard` on Kubernetes, log shipping| Wazuh: Monitors security events within the cluster, Agents monitor and report to the Manager `edge-01`. Surica: Monitors traffic in/out the cluster |
| PostgreSQL & Student Platform | FastAPI backend, static frontend, Dockerfile, CI image build, PostgreSQL, TLS ingress | `PostgreSQL` is the database that stores the records and the `Sudent Platform` is the interface | 

---

### This role has 2 parts
1. **CI**: Whenever a developer puhes some code onto a **SPECIFIC** `dir` automated checks for errors are done
2. **CD**: When those checks are complete and valid, the code can now automatically be deployed

### Tools used:
1. `Argo CD` --> watches a `dir` that folder acts a single source of truth for what the cluster should match, this is called `GitOps`
- Handles kubernetes files called YAML manifests

2. Gihub Actions (CI) --> a built-in github robot that checks the manifests in a `dir` whenever a push or pull request is made

### Automated Checks:
Found out that all 3 files have the same skeleton, which is an Argo CD application which specifies what can be deployed onto the cluster.

There's 2 ways to deploy an application.
#### Ways to deploy an application
1. traefik.yaml
2. ingress-smoke-test.yaml

`Prometheus` and `Grafana` usually arive as **Helm Charts** so we use both ways.
We write an application file with a `values` block.
##### Functionality
The platform pieces live in `resources/ foders`

root is the manager, `root-application.yaml` says watch `gitops/applications` on the dev branch, recurse into subfolders and deploy everything you find there

#### What CI Checks:

|  | Job | What it watches for |
| --- | ---| --- |
| 1. | YAML | Checks indentation Typos |
| 2. | Manifests | Checks files in `gitops/resources` |
| 3. | Secretes | No Secretes are in plain text |
| 4. | Terraform & Ansible | Checks tidiness (formatting and lint checks) |

#### Checks (Wokflow file)
After creating the Yaml check, I ran into an error upon testing it
(used `yamllint` to test)

```html
<span style="color: red;">Error</span>
Turned out it was a syntax error on the workflow file which I caught using `git diff --cached` before commiting

```

---

### Part A: Prometheus, Grafana and dashboards

#### Prometheus
> Note: A Helm chart is a package containing the instructions and the templates needed to install an application into kubernetes

**Prometheus** checked those helm charts' settings before writing the config. We found that the chart hadn't specified storage class, but that means the storage request would sit pending. So, we had to explicitly configure the storage class to `cinder-ssd` since our cluster had `cinder-ssd` for a storage class.

The `up` query was used to verify after merge

#### Grafana
**Grafana** found that 

