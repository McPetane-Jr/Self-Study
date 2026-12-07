Week 3 Contribution Summary: Pride (CI/CD, Telemetry and Security)
Written from the session logs, limited to what was actually done. Part A and the CI work are fully done and verified. Part B is done and verified. Part C is only partly done.
At a glance

Area
What was delivered
How it reached dev
Status
CI
GitHub Actions YAML-lint check (ci.yaml, .yamllint.yaml)
PR #14, reviewed and merged by Kieren
Done, check passes
Prometheus
Argo CD app, chart 30.0.0, 10Gi cinder-ssd disk
PR (#15 per the log), reviewed and merged
Done, 23 of 23 targets up
Grafana
Argo CD app, community chart 14.5.0, sealed admin secret, Prometheus datasource
PR (#16 per the log), reviewed and merged
Done, pod 2/2 Running
Dashboards
Three Git-managed dashboards (node health, Kubernetes health, platform health)
PR #18, reviewed and merged
Done and verified
Wazuh and Suricata
Wazuh manager and Suricata on edge-01, agents on all 5 VMs, Wazuh indexer and dashboard on Kubernetes, log shipping
Committed straight to dev (no PR)
Done, benign drill verified
Student Project Platform
FastAPI backend, static frontend, Dockerfile, CI image build, PostgreSQL, TLS ingress
Committed straight to dev (no PR)
Partly done, app pod not yet running
1. Groundwork: access to the cluster
Why: the cluster is private, and the README says kubectl may only be used on k8s-cp-01.
• Set up WireGuard inside WSL with my own keys and connected to the team VPN.
• Created an SSH key, had it added, and logged in to the control plane.
• Did a read-only baseline check of nodes, pods and Argo CD apps so that later problems could be compared with a known-good state.
Where I struggled: nothing major. The first SSH attempt failed with "Permission denied" because my SSH public key had not yet been added by Kieren.
2. CI: YAML lint workflow (PR #14)
Why: Argo CD deploys whatever is merged to dev, so a YAML mistake could break the live cluster. A check on every pull request catches that before the merge.
• Wrote .github/workflows/ci.yaml, which lints the YAML in gitops/ on every PR to dev.
• Added .yamllint.yaml to turn off one noisy rule (missing newline at end of file), because the first local run failed on four teammates' files.
Where I struggled:
• A terminal command got stuck waiting for input, and I had to cancel it and recreate the file with an editor.
• A line was pasted in the wrong place in the workflow file. I caught it by reading git diff --cached before committing.
• The first git push failed because GitHub no longer accepts passwords, so I had to log in with a token-based method.
• GitHub showed "Ready to merge" with no review, which suggests branch protection on dev is not switched on. I raised it with Kieren.
3. Part A: Prometheus, Grafana and dashboards
Why: the README asks for live metrics, a Git-managed dashboard, and proof that real data is flowing, not just that pods are running.
• Prometheus: checked the chart's real default settings before writing the config. Pinned the chart version, named the storage class cinder-ssd explicitly (the cluster has no default class), switched off alertmanager and pushgateway, and set resource requests. After the merge, verified with the up query that all 23 scrape targets report 1, and posted that as evidence on the PR.
• Grafana: found that the original Grafana chart repository is marked deprecated, so used the grafana-community chart instead. Set the update strategy to Recreate (a one-pod disk cannot be mounted by two pods at once), enabled persistence, wired Prometheus as the default datasource, and kept the admin password out of Git by using a SealedSecret created with kubeseal.
• Dashboards: three dashboards stored as labelled ConfigMaps that Grafana's sidecar loads automatically. The queries use the real job and label names found earlier instead of guesses. Verified on the cluster after the merge and posted evidence on the PR.
Where I struggled:
• The first Grafana health check failed because Grafana's container has no shell or wget. I tested through the Service instead.
• The first dashboards PR (#17) was opened against main by mistake. I noticed before anyone merged it, closed it, and reopened it against dev (PR #18).
• Because of the wrong base branch, the CI check did not run on that first PR. This is a good example of why the base branch matters.
4. Part B: Wazuh and Suricata
Why: the README asks for host security events (Wazuh) and network intrusion detection (Suricata), plus a fresh, reconstructable benign test event.
• Created a local, git-ignored Ansible inventory and got SSH access to every VM (teammates added my key to edge-01 and k8s-cp-01 first, the others later).
• Added Wazuh manager and Suricata (IDS mode) tasks to edge.yml and ran the agent playbook, so all 5 VMs show as Active in Wazuh (IDs 000 to 004).
• Deployed the Wazuh indexer and dashboard on Kubernetes through Argo CD, with credentials as a SealedSecret. The indexer has a 20Gi cinder-ssd disk and the dashboard answers over HTTPS at the internal Wazuh hostname.
• Shipped logs from edge-01 to the Wazuh indexer, and ran a benign detection drill. The Suricata rule (sid 9000001) fired, was written to eve.json, and was indexed in Wazuh within about two seconds.
Where I struggled:
• SSH access: edge-01 only accepted the original team key at first, so I had to wait for a teammate to add mine.
• Wazuh repo URL: the first Ansible run failed because the Wazuh package repository address was wrong.
• My own VPN tunnel dropped: my WireGuard peer had been added by hand, and when Ansible restarted WireGuard on edge-01 it reloaded the config without my peer. The fix was to add my peer permanently to edge.yml (a duplicate entry was cleaned up afterwards).
• Argo ordering: the Wazuh secret was applied before the wazuh namespace existed. The fix was a separate app that creates the namespace first.
• Wazuh indexer and dashboard: both stayed unready until the indexer read the right config file path and HTTP settings, and until the dashboard got its own config.
• Ingress path: traffic enters through api-lb-01, not directly on a worker, so my first test address timed out.
• Log shipper: Filebeat would not talk to OpenSearch (a _license check), then hit a seccomp problem. I switched to Fluent Bit, which indexed 1,382 events straight away.
• Suricata: several separate problems, in turn: an undefined GENEVE_PORTS variable, duplicated settings blocks, a checksum setting for the VirtIO network card, and /var/log/suricata owned by root while Suricata runs as its own user, which left eve.json empty.
5. Part C: Student Project Platform (partly done)
Why: Week 4 needs a small authenticated platform with a database that the agent can use.
• Built a FastAPI backend (health, metrics, login, logout, status) and a static frontend with an Astro-style layout. It is not a full Astro build, so this should not be described as one.
• Added a Dockerfile and a GitHub Actions workflow that builds the image into GHCR with an immutable sha-<commit> tag.
• Deployed PostgreSQL (5Gi cinder-ssd disk, running) and a TLS ingress at the internal platform hostname through Argo CD.
Where it stands:
• The app pod is in ImagePullBackOff, because the GHCR package is private and the cluster cannot pull it.
• Not yet done: browser login and logout test, PostgreSQL pod-deletion persistence test, TLS check in a real browser, the provenance manifest, and the final Week-3 PR with the acceptance gate.
6. Things the team needs to know
How changes reached dev. The CI and Part A work all went through pull requests reviewed and merged by Kieren. The Part B and Part C changes were committed and pushed directly to dev, about two dozen commits, without pull requests. CONTRIBUTING.md says not to do this, and because Argo CD deploys dev, those changes went live without review. The team should review them after the fact, and the README gate expects a reviewed Week-3 PR.
Security follow-ups.
• A personal GitHub token (from my stored git credentials, with repo scope) was used to build a GHCR pull secret, passed through an SSH command line, and sealed into Git. That token should be revoked and replaced, and the secret removed from the cluster.
• The latest commit on dev (19d077b) sealed a literal placeholder instead of a real token. That sealed file should be removed.
• The Grafana and other admin passwords were printed once in my terminal. They need to be stored in a password manager.
Next steps. Fix the image pull (make the package public, or use a properly scoped read:packages token created without passing it on a command line), then run the login, TLS and persistence tests, write the provenance manifest, and open the Week-3 PR.
Tools used
Claude and then Gemini were used as step-by-step guides. The commands were run by me on the real infrastructure.