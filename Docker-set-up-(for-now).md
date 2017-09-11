
- Service coordination: `dockercompose.yml` file at root of main repository

- **Django/UI** - Dockerfile in main repository with usual name `Dockerfile`
  - Docker hub autobuild setup: https://hub.docker.com/r/rprasad7/tworavens-ui

- **Rook services** - Dockerfile in main repository with name `Dockerfile-rook`
  - Docker hub autobuild  setup: https://hub.docker.com/r/rprasad7/tworavens-r-service

- **gRPC service** - Dockerfile in main repository with name `Dockerfile-grpc`

- **Nginx front** - config file in main repository under ... tworavensproject/setup/nginx/tworavens.conf


