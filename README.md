# Kubernetes Setup Guides

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.35%20%7C%20v1.36-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![kubeadm](https://img.shields.io/badge/kubeadm-multi--node-2b2b2b?style=flat-square)
![kind](https://img.shields.io/badge/kind-v0.33.0-2b2b2b?style=flat-square)
![minikube](https://img.shields.io/badge/minikube-Docker%20driver-2b2b2b?style=flat-square)
![Calico](https://img.shields.io/badge/Calico-v3.33.1-2b2b2b?style=flat-square)
![containerd](https://img.shields.io/badge/containerd-runtime-2b2b2b?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-required-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS-EC2-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

Step-by-step guides for setting up Kubernetes three ways. Each guide is a single HTML page with copyable commands, expected output for every step, a troubleshooting table and links to the official documentation. Pages have a light and a dark theme.

## Guides

| Guide    | File                             | Use it for                                                                | Nodes                             |
| -------- | -------------------------------- | ------------------------------------------------------------------------- | --------------------------------- |
| kubeadm  | [`kubeadm.html`](kubeadm.html)   | A real multi-node cluster on Ubuntu or AWS EC2 with containerd and Calico | 1 control plane + workers         |
| kind     | [`kind.html`](kind.html)         | Kubernetes in Docker, with an optional web UI and Calico cluster          | Multi-node, in containers         |
| minikube | [`minikube.html`](minikube.html) | A quick local cluster with the Docker driver, Web UI and add-ons          | Single node (multi-node optional) |

### Which one should I pick?

- **kubeadm** to learn how a real cluster is built, or to run one on several machines.
- **kind** for fast, disposable multi-node clusters on one machine, and for CI.
- **minikube** for the quickest local start with built-in add-ons.

## How to view the guides

GitHub shows `.html` files as source code, so use one of these:

1. **Download and open locally.** Clone the repo, then open the file in a browser.

   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   xdg-open kubeadm.html        # Linux
   open kubeadm.html            # macOS
   ```

2. **GitHub Pages.** In the repository, go to **Settings**, then **Pages**, choose the `main` branch and the `/ (root)` folder, and save. The guides are then served at `https://<your-username>.github.io/<your-repo-name>/kubeadm.html`, and the same pattern works for `kind.html` and `minikube.html`.

The pages load fonts from Google Fonts. Offline, they fall back to system fonts and still work.

## Formatting

Install the pinned formatter with `npm ci`. Run `npm run format` to format the documentation, or `npm run format:check` to check formatting without changing files.

## Tool versions used

| Component                    | Version                                             |
| ---------------------------- | --------------------------------------------------- |
| Kubernetes (kubeadm)         | v1.36                                               |
| Kubernetes (kind node image) | v1.35.8                                             |
| kind                         | v0.33.0                                             |
| Calico                       | v3.33.1                                             |
| Cluster web UI               | Optional Headlamp; Kubernetes Dashboard is archived |
| minikube                     | latest release                                      |

Versions follow the reference commands. Confirm they are current in the official documentation before a production install.

## Official documentation

- [kubeadm: install](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) and [create a cluster](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Container runtimes (containerd)](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [minikube get started](https://minikube.sigs.k8s.io/docs/start/)
- [Calico on self-managed Kubernetes](https://docs.tigera.io/calico/latest/getting-started/kubernetes/self-managed-onprem/onpremises) and [Calico on kind](https://docs.tigera.io/calico/latest/getting-started/kubernetes/kind)
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

## Credits

Based on the setup material in [LondheShubham153/kubestarter](https://github.com/LondheShubham153/kubestarter.git), rewritten and corrected against the current official documentation.
