# calfur-dev

The repository responsible to deploy projects on my server

## Website

https://calfur.dev

[![Deploy to Kubernetes (calfur-001)](https://github.com/Calfur/calfur-dev/actions/workflows/deploy.yml/badge.svg)](https://github.com/Calfur/calfur-dev/actions/workflows/deploy.yml)

## How to prepare a new server

### SSH

Inspect current settings with:

- ssh: `sudo sshd -T`
- firewall: `sudo ufw status verbose`

Backup SSH settings with:

- `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`

Update settings with:

- Disable PasswordAuthentication
  - `sudo sed -i 's/^#\?PasswordAuthentication .*/PasswordAuthentication no/' /etc/ssh/sshd_config`
  - `sudo systemctl reload ssh`
- Change port (don't use 22)
  - `sudo sed -i 's/^#\?Port .*/Port 22/' /etc/ssh/sshd_config`
  - `sudo systemctl reload ssh`
  - `sudo ufw allow 22/tcp`
  - `sudo ufw delete allow 22/tcp`
  - `sudo ufw reload`

Maybe a restart of the server helps in case of something going wrong.

### Kubernetes

The https certificate setup is based on this guide: https://doc.traefik.io/traefik/user-guides/crd-acme/#traefik-crd-lets-encrypt.

#### Install K3s

https://docs.k3s.io/quick-start

Make sure the host uses cgroup v2 before installing/upgrading K3s:

- `cat /proc/cmdline`
- `stat -fc %T /sys/fs/cgroup` (should be `cgroup2fs`)
- if needed, set kernel args in `/etc/default/grub`: `systemd.unified_cgroup_hierarchy=1 cgroup_no_v1=all`, then run `sudo update-grub` and reboot

Install K3s (keep Traefik disabled because it is managed by this repository):

- `curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik" sh -s -`

#### Run the GitHub Action

Make sure the secrets SERVER_IP, SERVER_USER and SSH_PRIVATE_KEY are configured correctly.

#### Keep K3s healthy

- If deploy fails with `the server has asked for the client to provide credentials`:
  - admin certificate is likely expired (happens once a year)
  - `sudo systemctl restart k3s`
- Check version:
  - `k3s --version`
- Upgrade carefully:
  - keep `--disable traefik` on upgrades
  - example: `curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik" sh -s -`
- Validate after upgrade:
  - `sudo systemctl is-active k3s`
  - `kubectl get nodes -o wide`
  - `kubectl get pods -A`
  - `k3s certificate check --output table`

#### Enable temporary port forwarding to create the first https certificate

kubectl port-forward --address 0.0.0.0 service/traefik 443:443 -n default

#### How to uninstall K3s

https://docs.k3s.io/installation/uninstall

/usr/local/bin/k3s-uninstall.sh

#### How to cleanup disk space

List all images:

- sudo crictl images

List used images:

- sudo crictl ps

Get total space used by images:

- sudo du -sh /var/lib/rancher/k3s/agent/containerd

Delete unused images:

- sudo crictl rmi --prune

## Current server calfur-001

### Resource ownership and cleanup

Maintain application entries in `kubernetes/kustomization.yaml`. Labels identify
the application (`app.kubernetes.io/part-of`) and repository ownership
(`calfur.dev/managed-by: calfur-dev`). After workloads are healthy, deployment
automatically removes owned Deployments, Services, IngressRoutes and Middlewares
in `default` that are no longer declared. Storage, Secrets, CRDs and RBAC are retained.

### Persistent storage

Claims that hold data worth keeping use the StorageClass `local-path-retain`
(`kubernetes/storage/`). It uses the K3s local-path provisioner, but its volumes
are kept when their claim is deleted. Data lives on the node under
`/var/lib/rancher/k3s/storage/`. A released volume must be deleted manually with
`kubectl delete pv <name>` and its folder removed. Always set `storageClassName`
explicitly: the storage class of an existing claim cannot be changed.

### Connect to server

-   SSH with private key & password
-   Termius or Terminal with credentials from KeePass

### Open Traefik Dashboard

- Traefik dashboard (requires `--api.insecure`): on the server, run `kubectl -n default port-forward deployment/traefik 8080:8080`.
- On your computer, open an SSH tunnel: `ssh -N -L 8080:127.0.0.1:8080 root@calfur-001` (use your server's SSH credentials and port).
- Keep both commands running and open [the Traefik dashboard](http://localhost:8080/dashboard/) in your browser.

### Useful commands

- docker build -t nginx-calfur-dev .
- docker stop nginx-proxy
- docker rm nginx-proxy
- docker run -d --name nginx-proxy --network webnet -p 443:443 nginx-calfur-dev

#### Debug:

- kubectl get pods --all-namespaces\
  -L app.kubernetes.io/part-of
- kubectl logs traefik-b5965ccd-wdklg
- cd ../letsencrypt/
- kubectl delete pods --all
- kubectl logs -n default deployment/traefik --tail=50
- kubectl get ingressroute,ingress,svc,deploy,pod -n default | cat
- kubectl get all,ingressroute,middleware -l app.kubernetes.io/part-of=party-battle -o wide
- kubectl get all,ingressroute,middleware -l app.kubernetes.io/part-of=watermark-webapp -o wide
