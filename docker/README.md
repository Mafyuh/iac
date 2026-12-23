I used Docker exclusively for many years before learning Kubernetes, and I still rely on it regularly, especially for testing new images, since it's simple to get things running.

When a containerized service proves useful and becomes part of my routine, I migrate it to Kubernetes—_if_ it's feasible to do so.

That said, some services like **Jellyfin** will likely remain on Docker permanently, as it uses a dedicated GPU on a standalone host that isn't practical to add to the Kubernetes cluster. Additionally, some complex multi-container applications like **Kasm** or **Wazuh** are either unstable on Kubernetes or lack proper support, making Docker the better option for those.

## 📁 Folder Structure

- Each subfolder contains a `docker-compose.yml` or `compose.yaml` file for a specific service or stack.
- Custom Dockerfiles for CI/CD and utility images are in [`Dockerfiles/`](Dockerfiles/README.md).

## 🚀 Deployment

Stacks are deployed by [Dockhand](https://github.com/Finsys/dockhand), which runs in [Kubernetes](../kubernetes/apps/default/dockhand) and syncs the compose files from this repo. Each host runs the [Hawser](hawser/compose.yml) agent, which connects back to Dockhand.

## 🔐 Secrets Management

Secrets are referenced as environment variables in the compose files. Dockhand reads the values from Bitwarden Secrets by name and injects them at deploy time, so the secret name in Bitwarden has to match the variable name.
