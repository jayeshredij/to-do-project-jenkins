#code for execute shell

#!/usr/bin/env bash
set -e

APP="node-todo-app"
PORT=8000
TAG="${BUILD_NUMBER:-latest}"           # or use ${GIT_COMMIT:0:7}

echo "==> Build image"
docker build --pull -t "$APP:$TAG" .

echo "==> Stop & remove old container if present"
docker ps -aq -f "name=^${APP}$" | xargs -r docker rm -f

echo "==> (Re)tag as latest and run"
docker tag "$APP:$TAG" "$APP:latest"
docker run -d --name "$APP" -p "$PORT:$PORT" "$APP:latest"
