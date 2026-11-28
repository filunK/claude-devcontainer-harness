# Claude Devcontainer

Devcontainer harness for Claude code

## CLI

```bash
# build
devcontainer build

# build without cache\
devcontainer build --no-cache

# boot
devcontainer up

# status
docker container ps -a --filter "label=devcontainer.local_folder=$(pwd)"

# bash in devcontainer
devcontainer exec bash

# stop
docker container stop $(docker container ps -q --filter "label=devcontainer.local_folder=$(pwd)")

# down
docker container rm -f $(docker container ps -aq --filter "label=devcontainer.local_folder=$(pwd)")
```