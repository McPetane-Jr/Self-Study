# TOOL Used

**Quick Tool Refresher (What Each Tool Does)**
1. Ansible: An agentless automation tool that connects from your WSL laptop over SSH to configure servers (installing packages, writing config files, starting services) identically and repeatably.

2. Wazuh Manager (on edge-01): The central host-security server that receives security logs, file-integrity changes, and authentication events from Wazuh agents across your VMs and evaluates them against security rules.

3. Wazuh Agent (on every VM): A lightweight sensor installed on each Linux VM (edge-01, api-lb-01, k8s-cp-01, k8s-worker-01, k8s-worker-02) that watches system logs, authentication attempts, and critical files, shipping them to Wazuh Manager.

4. Suricata (on edge-01 in IDS mode): A network Intrusion Detection System (IDS) that passively inspects packets crossing edge-01's network interface (eth0) and writes structured security alerts to /var/log/suricata/eve.json without blocking legitimate traffic.

5. Filebeat (on edge-01): A log shipper that forwards alerts from Wazuh Manager (and Suricata's eve.json) into the Wazuh Indexer in Kubernetes.

6. Wazuh Indexer & Dashboard (in Kubernetes, Step 7): OpenSearch-based storage and web UI deployed via Argo CD that indexes Wazuh/Suricata alerts and lets you search and visualize them.

7. Prometheus & Grafana (already live in Kubernetes): Prometheus scrapes time-series resource metrics (CPU, RAM, disk, pod health), and Grafana renders those metrics in Git-managed dashboards.