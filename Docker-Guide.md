## Installing Docker (Compose)

MADSci makes heavy use of Docker and Docker Compose for orchestration and containerization. To take advantage of these capabilities, you will need to install Docker and Docker Compose. There are multiple ways to install Docker, and the best method will depend on your operating system and your organization's policies. Here are some options:

- [Docker Desktop](https://docs.docker.com/install/): Docker Desktop is a product offered by Docker Inc. that provides a graphical interface for managing Docker containers and images. It will include everything you need to use Docker on your platform, but is a licensed product. At time of writing, it is free for certain users (such as personal and education), but not for large organizations. ANL Users: Docker Desktop is not licensed by ANL and **CAN NOT** be used on ANL computers.
- [Rancher Desktop](https://rancherdesktop.io/): Rancher Desktop is a free, open-source alternative to Docker Desktop. It is built on the same open-source project as Docker Desktop, but is not a licensed product. It is available for Windows, Mac, and Linux. We recommend this option for Mac and Windows users.
- [Docker Engine](https://docs.docker.com/engine/install/): Docker Engine is the open-source project that Docker Desktop is built on. It is free to use, but does not include a graphical interface. It can only be installed on Linux systems, or in Windows Subsystem for Linux (WSL).

Other options exist, including [Podman](https://podman.io/). In theory, any container runtime that supports Docker Compose and is compatible with the [Open Container Initiative](https://opencontainers.org/) formats should work, but the reality is that there may be unexpected bugs or incompatibilities and we can't test every option.

### Platform Specific Notes

#### Windows

We recommend using [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install) (WSL2) to run Docker. You can install [Docker Desktop](https://docs.docker.com/install/) (depending on licensing; not on ANL computers) or [Rancher Desktop](https://rancherdesktop.io/) to provide docker in WSL.

After installing WSL and either Rancher Desktop or Docker Desktop, you will need to go into the Desktop application's preferences and enable the WSL integration. This will allow you to use the Docker CLI in WSL.

If using Rancher Desktop, make sure you select the `dockerd (moby)` container engine during install or in the preferences.

For [Docker Desktop](https://docs.docker.com/install/), please ensure you have the following set:

- Under `Settings -> Resources -> Network`, set "Enable Host Networking"

#### MacOS

We recommend using [Rancher Desktop](https://rancherdesktop.io/) to run Docker. This is the current solution for developers using Mac on our own team, and therefore the best tested solution. Alternatively, [Docker Desktop](https://docs.docker.com/install/) is also an option (depending on licensing; not on ANL computers).

For [Rancher Desktop](https://rancherdesktop.io/), some settings are currently required to avoid permissions issues with bind-mounted volumes:

- Under `Preferences -> Container Engine -> General`, select `dockerd (moby)`
- Under `Preferences -> Virtual Machine -> Emulation`, select `VZ`
- Under `Preferences -> Virtual Machine -> Volumes`, select `virtiofs`

For [Docker Desktop](https://docs.docker.com/install/), please ensure you have the following set:

- Under `Settings -> Resources -> Network`, set "Enable Host Networking"

#### Linux

We recommend using [Docker Engine](https://docs.docker.com/engine/install/) to run Docker. This is the current solution for developers using Linux on our own team, and therefore the best tested solution. Alternatively, [Docker Desktop](https://docs.docker.com/install/) is also an option (depending on licensing; not on ANL computers), and [Rancher Desktop](https://rancherdesktop.io/) should also work.

## Using Docker and Docker Compose

Docker and Docker Compose are complex, powerful tools with many features, and it would be impossible to cover them in great detail here. For more information, see the [Docker documentation](https://docs.docker.com/) and [Docker Compose documentation](https://docs.docker.com/compose/), as well as any relevant documentation for the specific implementation you are using (e.g. [Rancher Desktop documentation](https://rancherdesktop.io/docs/)).

There are also many great articles, blogs, tutorials, and cheatsheets covering these tools for beginners. A few examples:

- [Docker Quickstart](https://docs.docker.com/get-started/)
- [Docker Cheatsheet](https://dockerlabs.collabnix.com/docker/cheatsheet/)
- [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/)

We make use of the following concepts and capabilities of Docker (Compose), and recommend at least a basic familiarity with each:

- Containers
- Images
- Dockerfiles
- Compose Files
- Environment Variables and `.env` Files
- Volumes
