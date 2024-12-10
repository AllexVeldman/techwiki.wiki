# Docker
Fedora includes podman, which can be set up to act like docker.
To run `docker compose`, there needs to be a wrapper to handle the compose files.
podman-compose would do it, if it had support for the `--wait` option.

docker-compose works, I just copied the executable into `~/.docker/cli-plugins/docker-compose`.
Can't remember where the executable came from though..

## Podman daemon
To auto-start the podman daemon whenever something connects to a socket ,you'll need to enable the `podman.socket` service `systemctl enable --user podman.socket`.
This will trigger `podman.service`.
To check it's status: `systemctl status --user podman.service`