### Overview

The diagram below shows the relationship between the TwoRavens application, web users, a TA2 application, and an available file system to be specified at runtime.

![diagram](https://github.com/raprasad/TwoRavensNotes/blob/master/imgs/containers_01.png?raw=true "diagram")

---

### Dockerfiles

This gives a high-level view of the 3 to 4 Dockerfiles needed for an initial run of TwoRavens

![diagram](https://github.com/raprasad/TwoRavensNotes/blob/master/imgs/dockerfile_notes_01.png?raw=true "diagram")

### Docker compose

We are not using it for the integration next week but this may be helpful to see how a docker compose file sets up relationships between services.  Each service (nginx, rook-service, tworavens) has its own Dockerfile that the `build` statement points to.  (From https://github.com/raprasad/TwoRavens-docker)

For our deployment kubernetes will take on the role of deploying containers in an openstack environment.

```yaml
version: '3'

services:
  nginx:
    build: ./nginx
    links:
      - rook-service:rook-service
      - tworavens:tworavens
    ports:
      - "8060:8060"
    depends_on:
      - tworavens
      - rook-service
  rook-service:
    build: ./rook-service
    ports:
      - "8000"
  tworavens:
    build: ./tworavens
    links:
      - rook-service
    #command: python3 manage.py runserver 0.0.0.0:8080
    ports:
      - "8080"
```