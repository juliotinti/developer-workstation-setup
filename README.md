# Developer Workstation Setup

An Ansible playbook for bootstrapping a complete backend development workstation on Ubuntu. Set up Java, Go, Node.js, Docker, Kubernetes, and AI coding assistants with a single command instead of configuring every tool manually.

The goal is to make switching machines, rebuilding a development environment, and preparing for new projects as straightforward and repeatable as possible.

## What's included

| Category | Tools |
| --- | --- |
| Java | Azul Zulu OpenJDK 11, 17, 21 and 25 (LTS), SDKMAN!, Maven, Gradle |
| Languages and runtimes | Go, Node.js LTS, npm, NVM, Python 3, pip, pipx, venv |
| Containers | Docker Engine (native), Docker CLI, containerd, Docker Compose v2, Docker Buildx |
| Kubernetes | kubectl, Kind, Helm 4 |
| AI coding assistants | OpenAI Codex CLI, Claude Code, Kiro CLI |
| Development | Git, curl, wget, jq, Make, build-essential, HTTPie, ripgrep, fzf, tmux |
| System utilities | htop, tree, zip, unzip, xz-utils, file, bash-completion, ca-certificates, GnuPG, ACL |
| Networking and debugging | OpenSSH client, rsync, ShellCheck, DNS utilities, ping, Netcat, lsof, strace |

The playbook also configures Bash, developer-friendly aliases, environment variables, and a `~/projects` directory.

## Requirements

- Ubuntu on AMD64 (`x86_64`) or ARM64 (`aarch64`). Other Linux distributions, macOS, and native Windows are not supported by this playbook.
- A regular user account with `sudo` privileges.
- Internet access to the Ubuntu repositories, package registries, and official tool distribution endpoints.
- Ansible installed on the target workstation.
- A supported Ubuntu release for Docker's official APT repository, with `systemd` running if Docker is enabled.

WSL2 is supported by design when running Ubuntu with systemd enabled. Tool availability may vary by architecture and Ubuntu release.

## Quick start

### 1. Install Ansible and Git

```bash
sudo apt update
sudo apt install -y ansible git
```

### 2. Clone this repository

Copy the clone URL from the repository's **Code** menu on GitHub and replace the example URL below with it:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git dev-setup
cd dev-setup
```

### 3. Run the playbook

```bash
ansible-playbook dev-setup.yml -K
```

`-K` prompts for your sudo password. Run Ansible as your regular user, **not** with `sudo ansible-playbook`. System packages are installed with privilege escalation, while SDKMAN!, NVM, and AI coding assistants are configured for your user account.

### 4. Reload your environment

```bash
source ~/.bashrc
```

Log out and back in to activate Docker group membership, or run the following in an interactive terminal:

```bash
newgrp docker
```

## Configuration

Default settings are defined in the `vars` section of [`dev-setup.yml`](dev-setup.yml). You can edit them or override them using Ansible extra variables (`-e`).

| Variable | Default | Description |
| --- | --- | --- |
| `java_majors` | `[11, 17, 21, 25]` | Zulu JDK major versions to install |
| `java_default_major` | `17` | Default Java major version |
| `java_versions` | `{}` | Optional exact SDKMAN! identifiers, keyed by major version as a string |
| `node_version` | `lts/*` | Node.js version selector for NVM |
| `nvm_version` | `v0.41.0` | Pinned NVM installer release |
| `go_version` | `''` | Latest stable Go on a fresh installation, or an exact version |
| `kind_version` | `v0.33.0` | Kind release used if Kind is absent |
| `kubectl_version` | `v1.37.0` | Pinned kubectl release |
| `install_docker` | `true` | Install native Docker Engine |
| `docker_add_user_to_group` | `true` | Add your user to the Docker group |
| `install_kubernetes` | `true` | Install kubectl, Kind, and Helm |
| `create_kind_cluster` | `false` | Create a local Kind cluster during provisioning |
| `kind_cluster_name` | `dev` | Name of the optional local cluster |
| `install_codex` | `true` | Install OpenAI Codex CLI |
| `install_claude` | `true` | Install Claude Code |
| `install_kiro` | `true` | Install Kiro CLI |
| `base_packages` | See playbook | Ubuntu packages installed by APT |

### Examples

Use Java 25 as the default:

```bash
ansible-playbook dev-setup.yml -K -e java_default_major=25
```

Provision the workstation and create a local Kubernetes cluster:

```bash
ansible-playbook dev-setup.yml -K -e create_kind_cluster=true
```

Skip Docker, Kubernetes, and the AI coding assistants:

```bash
ansible-playbook dev-setup.yml -K \
  -e '{"install_docker":false,"install_kubernetes":false,"install_codex":false,"install_claude":false,"install_kiro":false}'
```

Pin a specific Java 17 release (use an identifier available in `sdk list java`):

```bash
ansible-playbook dev-setup.yml -K \
  -e '{"java_versions":{"17":"17.0.21.1+2-zulu"}}'
```

For structured values such as lists and mappings, use JSON extra variables as shown above. Alternatively, place overrides in a local YAML file and pass it with `-e @local-vars.yml`.

## Selective installation

Use Ansible tags to install only the components you need. On a fresh machine, include the `base` tag and the relevant dependencies, or run the full playbook first.

| Tag | Component |
| --- | --- |
| `base` | Base Ubuntu packages |
| `java` | SDKMAN!, Zulu JDKs, Maven, Gradle |
| `go` | Go toolchain |
| `docker` | Native Docker Engine, Compose, Buildx |
| `kubernetes` | kubectl, Kind, Helm, optional cluster |
| `node` | NVM, Node.js, npm |
| `ai` | All enabled AI coding assistants |
| `codex` | Codex CLI |
| `claude` | Claude Code |
| `kiro` | Kiro CLI |

Examples:

```bash
# Only Java and build tools (including prerequisites)
ansible-playbook dev-setup.yml -K --tags base,java

# Go and Kubernetes tooling with Docker
ansible-playbook dev-setup.yml -K --tags base,go,docker,kubernetes

# All AI assistants, including Node.js for Codex
ansible-playbook dev-setup.yml -K --tags base,node,ai

# Claude Code only, with base packages
ansible-playbook dev-setup.yml -K --tags base,claude
```

The playbook's platform checks, directory preparation, Bash configuration, and post-install instructions run regardless of the selected tags. Kind installation requires Go at `/usr/local/go/bin/go` when Kind is not already available. Creating a Kind cluster also requires a working Docker daemon and Docker group access.

## Daily usage

### Java

Switch between installed standard Azul Zulu JDKs in your current Bash session:

```bash
java11
java17
java21
java25
```

These aliases select the highest matching installed Zulu version for the requested major version. SDKMAN! manages `JAVA_HOME` and `PATH`.

```bash
java -version
javac -version
echo "$JAVA_HOME"
sdk current java
mvn -v
gradle -v
```

### Go and Node.js

```bash
go version
go env GOPATH
node -v
npm -v
nvm ls
```

Go is installed in `/usr/local/go`. The playbook sets `GOPATH` to `~/go` and adds the Go and user-local binary directories to `PATH`.

### Docker

```bash
docker version
docker compose version
docker buildx version
docker run --rm hello-world
```

The playbook installs Docker Engine from Docker's official Ubuntu APT repository and enables its systemd service. Docker Desktop is not required and is not installed.

### Kubernetes

No cluster is created by default. Create one when you need it:

```bash
kind create cluster --name dev
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
helm version
```

The `k` alias is available for `kubectl`, with Bash completion configured.

```bash
k get pods -A
kind get clusters
```

To remove the local cluster when you are done:

```bash
kind delete cluster --name dev
```

This last command deletes the named cluster and its workloads; it is not part of the playbook.

### AI coding assistants

The assistants are installed without administrator privileges. Authentication is deliberately left to the user after provisioning:

| Tool | Version check | Sign in / launch |
| --- | --- | --- |
| Codex CLI | `codex --version` | `codex login` |
| Claude Code | `claude --version` | `claude` |
| Kiro CLI | `kiro-cli --version` | `kiro-cli login` |

No account credentials, API keys, or tokens are embedded in the playbook. Service accounts, subscriptions, and usage limits are managed separately by each provider.

## WSL2 setup

If you use Ubuntu inside WSL2, native Docker Engine requires systemd for this playbook. If systemd is not enabled, edit `/etc/wsl.conf` and merge the following into the existing configuration (do not overwrite unrelated settings):

```ini
[boot]
systemd=true
```

From Windows PowerShell, restart WSL:

```powershell
wsl --shutdown
```

Reopen Ubuntu and confirm that systemd is running:

```bash
ps -p 1 -o comm=
```

The output should be `systemd`. Then run the playbook normally.

If you already use Docker Desktop's WSL integration, avoid installing a second Docker Engine in the same distribution. Set `install_docker=false` and create any Kind cluster manually after verifying your Docker connection.

## Repeatability and updates

The playbook is designed to be rerunnable. It reuses installed tools where possible, manages its own Bash configuration block, and does not automatically delete existing Docker containers, volumes, or Kubernetes clusters.

This is a workstation bootstrap, not a fully version-locked environment or an automatic upgrade tool:

- Standard Zulu releases are selected automatically on fresh installs unless exact identifiers are configured. Existing matching JDKs are reused.
- Go is resolved to the latest stable release on a fresh install unless pinned. An existing `/usr/local/go/bin/go` is retained, even if `go_version` changes.
- NVM, Kind, and kubectl have pinned default versions in the playbook; existing NVM and Kind installations are retained. Review the pins before provisioning a new machine.
- Maven, Gradle, Helm, and AI assistants are installed when absent. Use their own supported upgrade mechanisms when needed.
- Node.js uses the requested NVM version selector and reuses a matching local installation when available.
- Docker and base packages are installed using APT with `state: present`, rather than being forcibly upgraded on each run.

For a syntax check before executing:

```bash
ansible-playbook dev-setup.yml --syntax-check
```

Full end-to-end provisioning has not been validated across all supported environments. A syntax check alone does not establish that upstream downloads, pinned releases, and package installations will succeed.

## Security and troubleshooting

- **Docker permissions:** membership in the `docker` group grants root-equivalent privileges. Set `docker_add_user_to_group=false` if you do not want this; then use an appropriate alternative for Docker access. The optional automatic cluster creation requires this group setting.
- **Existing Docker installations:** the playbook refuses to remove conflicting distribution-provided Docker/containerd packages automatically. Review the official migration instructions before changing existing installations. Also check for duplicate Docker APT repository entries if APT reports conflicts.
- **Downloads:** Go and kubectl downloads are checked against published SHA-256 checksums. Other components use their official repositories or installer scripts. Review the playbook and upstream installer scripts before running them, particularly on sensitive or managed machines.
- **Tool not found after installation:** open a new Bash terminal or run `source ~/.bashrc`. For Docker permissions, start a new login session or use `newgrp docker`.
- **Existing incomplete Go directory:** inspect `/usr/local/go` and move or remove it yourself if appropriate; the playbook intentionally refuses to overlay an incomplete directory.
- **Unavailable versions:** review the version variables and upstream release availability. For Java, use `sdk list java | grep zulu` to find the appropriate identifiers.
- **Ansible failures:** run the relevant tags with `-v` or `-vv` to inspect failure details. Do not publish logs containing secrets.

## Repository structure

```text
.
├── README.md
└── dev-setup.yml
```

## Official documentation

- [Ansible](https://docs.ansible.com/)
- [SDKMAN!](https://sdkman.io/usage/)
- [Azul Zulu](https://docs.azul.com/core/)
- [Go](https://go.dev/doc/install)
- [NVM](https://github.com/nvm-sh/nvm)
- [Docker Engine for Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Kubernetes CLI](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
- [Kind](https://kind.sigs.k8s.io/)
- [Helm](https://helm.sh/docs/)
- [Codex CLI](https://developers.openai.com/codex/cli)
- [Claude Code](https://code.claude.com/docs/)
- [Kiro CLI](https://kiro.dev/docs/cli/)

---

Built for a reproducible, productive backend engineering environment — from local development and distributed systems to AI-assisted software engineering.
