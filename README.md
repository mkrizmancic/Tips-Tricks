# Tips & Tricks

## Docker

### Convenience run script
For reference only, not runnable due to comments.
```bash
#!/bin/bash

# Script arguments. They can be skipped because of the provided defaults.
IMAGE_NAME=${1:-default_img}
CONTAINER_NAME=${2:-default_cont}

# Make a symlink for SSH agent's authentication socket.
# $SSH_AUTH_SOCK sometimes changes in certain systems. If we pass to Docker only the current path,
# if it changes in the future, the container will not be able to mount the non-existent path, and
# it will break. That's why we will pass a symlink. The symlink will not change, but the path it
# is pointing to can, and Docker will still run as expected. On systems where this socket changes,
# we also need to add this symlink command to .bashrc or a custom Docker start script.
ln -sf "$SSH_AUTH_SOCK" ~/.ssh/ssh_auth_sock

docker run \
  -it \
  # Set up network interfaces
  --network host \  # allow the container to use all the host's network interfaces
  --ipc host \      # use host for inter-process communication - allows ROS nodes in two containers to communicate without a network
  # Forward SSH agent to container
  --volume ~/.ssh/ssh_auth_sock:/run/ssh-agent \  # mount host's agent socket to a known path inside the container
  --env SSH_AUTH_SOCK=/ssh-agent \                # tell the container's SSH tools where to look for the socket
  # Allow Avahi (mDNS) local autodiscovery in container
  --volume /var/run/avahi-daemon/socket:/var/run/avahi-daemon/socket \
  # Pass USB devices to the container
  --volume /dev:/dev \                  # mount the whole /dev folder inside the container
  --device-cgroup-rule='c 188:* rmw' \  # but only allow (r)ead, (m)ove, (w)rite operations on devices with
  --device-cgroup-rule='c 166:* rmw' \  # major ID 188 (common for ttyUSB) and major ID 166 (common for ttyACM)
  # Allow graphical applications in a container
  --volume /tmp/.x11-unix:/tmp/.x11-unix \  # pass the X11 server's socket
  --env DISPLAY=$DISPLAY \                  # set the display in use (the same as current for host)
  # Set full terminal colors
  --env TERM=xterm-256color \
  # Set container name and define image in use
  --name $CONTAINER_NAME \
  $IMAGE_NAME

```
