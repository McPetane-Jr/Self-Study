# Deployment Guide

1. ~~Connect the 3 servers ~~
2. ~~Prep Host ~~
3. Boot the servers from the USB
4. Configure nix for that specific hardware
5. Install nixOS on the head
6. Install computes
7. Sync Config:
    During installation, nix generates hardware reports called `factor.json` for each machine
    All machines should be built from the same config for`slurm` to have constistent info about the hardware
    
````bash
git add hardware-configurations/ git commit -am "Configure competition hardware" just flake-check nixos-rebuild switch --flake path:.#head \    --target-host scc@$HEAD_UPLINK \    --sudo --ask-sudo-password export NIX_SSHOPTS="-J scc@$HEAD_UPLINK" nixos-rebuild switch --flake path:.#compute1 \    --target-host scc@10.0.0.2 \    --sudo --ask-sudo-password nixos-rebuild switch --flake path:.#compute2 \    --target-host scc@10.0.0.3 \    --sudo --ask-sudo-password
````

8. Verify the cluster
9. Build all Benchmarks
10. Check that Slurm can run jobs
11. Start submitting benchmarks

---

>## Sunday master checklist 
[] 1. Physical setup — Connect servers, power and mesh cables 
[] 2. Installer USB — Boot temporary Linux on servers 
[ ] 3. Hardware information — Collect IPs, MACs and disk IDs 
[ ] 4. Configuration — Edit cluster-configuration.nix and prepare keys [ ] 5. Head installation — Install NixOS remotely 
[ ] 6. Compute installation — Install both compute nodes 
[ ] 7. Synchronisation — Rebuild all three from the same configuration 
[ ] 8. Verification — Pass just verify 
[ ] 9. Benchmark builds — Run head-build-benchmarks.sh 
[ ] 10. Distribution — Confirm compute nodes have packages 
[ ] 11. MPI verification — Pass GNU and Intel ring tests 
[ ] 12. Practice jobs — Submit small HPL and HPCG cases

---

## Approach

1. We connected the monitor to the headnode
2. 
3. We connected the NICs to each other and recoreded the ports to find the MAC addrresses `ip -br addr`
 3.1. Set back, we couldn't see our disk configuration

4. We got stuck cause apparently the cluster is rejecting / not reading the flash drive and we're finding an alternative by downloading a certain tool on the drive the trying to put it back in so it reads
5. Installed a custom tool that lets it see the drive and used a partitition

- we ran commands like 
```bash
ls -li /dev/disk/by-id/scsi-3600062b22cf6cbc032a8c...
