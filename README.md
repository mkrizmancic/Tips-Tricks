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
#   $SSH_AUTH_SOCK sometimes changes in certain systems. If we pass to Docker only the current path,
#   if it changes in the future, the container will not be able to mount the non-existent path, and
#   it will break. That's why we will pass a symlink. The symlink will not change, but the path it
#   is pointing to can, and Docker will still run as expected. On systems where this socket changes,
#   we also need to add this symlink command to .bashrc or a custom Docker start script.
ln -sf "$SSH_AUTH_SOCK" ~/.ssh/ssh_auth_sock

# Set up X11 forwarding (for the display)
#   This setup allows GUI apps to run inside the Docker container and does not require giving xhost
#   permissions. We first set up paths to X11's security and socket for actual drawing. Then, we
#   get the host's current security cookie and change the permission that allows different hostnames
#   between the container and the host. We will later mount the security and drawing pipes so the
#   container can access them.
XAUTH=/tmp/.docker.xauth
XSOCK=/tmp/.X11-unix
xauth_list=$(xauth nlist :0 | tail -n 1 | sed -e 's/^..../ffff/')
if [ ! -f $XAUTH ]; then
    if [ ! -z "$xauth_list" ]; then
        echo $xauth_list | xauth -f $XAUTH nmerge -
    else
        touch $XAUTH
    fi
    chmod a+r $XAUTH
fi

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
  --volume /dev:/dev \                  # mount the whole /dev folder inside the container,
  --device-cgroup-rule='c 188:* rmw' \  # but only allow (r)ead, (m)ove, (w)rite operations on devices with
  --device-cgroup-rule='c 166:* rmw' \  # major ID 188 (common for ttyUSB) and major ID 166 (common for ttyACM)
  # Allow graphical applications in a container
  --volume $XSOCK:$XSOCK:rw \    # mount the graphic pipe for screen drawing
  --volume $XAUTH:$XAUTH:rw \    # mount the security file we created earlier
  --env "XAUTHORITY=${XAUTH}" \  # tell the container where to look for the security file
  --env DISPLAY=$DISPLAY \       # set the display in use (the same as current for host)
  # Set full terminal colors
  --env TERM=xterm-256color \
  # Set container name and define image in use
  --name $CONTAINER_NAME \
  $IMAGE_NAME
```

### Convenience start script (for use with the above run script)
```bash
#!/bin/bash

CONTAINER_NAME=${1:-default_cont}

# Set up X11 forwarding (display)
XAUTH=/tmp/.docker.xauth
xauth_list=$(xauth nlist :0 | tail -n 1 | sed -e 's/^..../ffff/')
if [ ! -f $XAUTH ]; then
    if [ ! -z "$xauth_list" ]; then
        echo $xauth_list | xauth -f $XAUTH nmerge -
    else
        touch $XAUTH
    fi
    chmod a+r $XAUTH
fi

# Set up SSH agent forwarding
ln -sf $SSH_AUTH_SOCK ~/.ssh/ssh_auth_sock

docker start $CONTAINER_NAME
docker attach $CONTAINER_NAME
```

## Logging
### Meaning of different logging levels

**DEBUG** - Information that you never need to see if the system is working properly.
- "Received a message on topic X from caller Y"
- "Sent 20 bytes on socket 9".

**INFO** - Small amounts of information that may be useful to a user.
- "Node initialized"
- "Advertised on topic X with message type Y"
- "New subscriber to topic X: Y"

**WARN** - Information that the user may find alarming, and may affect the output of the application, but is part of the expected working of the system.
- "Could not load configuration file from <path>. Using defaults."

**ERROR** - Something serious (but recoverable) has gone wrong.
- "Haven't received an update on topic X for 10 seconds. Stopping robot until X continues broadcasting."
- "Received unexpected NaN value in transform X. Skipping..."

**FATAL** - Something unrecoverable has happened.
- "Motors have caught fire!"
