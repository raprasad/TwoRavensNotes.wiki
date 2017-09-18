### to read:
  - official tutorial: https://docs.docker.com/get-started/#setup
  - docker compose example with django: https://docs.docker.com/compose/django/#create-a-django-project
     - We (unfortunately) are using Kubernetes instead of Docker compose but reading the above gives a feel for the idea
  - docker compose file close to what we're doing: https://github.com/raprasad/TwoRavens-docker/blob/master/docker-compose.yml

**kubernetes**
  - see PODS: https://kubernetes.io/docs/concepts/workloads/pods/pod/
---

### Some Terms
  - A **Dockerfile** is a text file containing instructions on how to create an **Image**
  - Once created, an **Image** can be “run”, “shared”, etc
  - Running an **Image** instantiates a **Container**.  
    - Example: The rook application will run in a separate **Container** -- its own web service

### Some relationships
- **Dockerfile** (text file) -> **Image** (binary blob) -> **Container** (running service/app/etc)
  - **Dockerfile** -> **Image** -> **Container** 
- (_build_  **Dockerfile**) -> **Image**   
- (_run_ **Image**) -> **Container**


### Container -> _New_ Image
  - You can ssh into a **Container**, make changes, and Save it as a _New_ **Image** .
     - **Container** -> _New_ **Image** 
  - Making a _New_ **Image** is great for dev, initial setup
  - However, changes to get to the _New_ **Image** should be captured in a **Dockerfile** or later recreation (what exactly did I do to make that image?) is difficult

### Sharing

- Many images are shared to Dockerhub.  This allows anyone to `pull` images down to their local machine
   - Once Docker is installed, you could write `docker pull ubuntu` and it would download an `ubuntu` **Image**
- Dockerhub can point to a **Dockerfile** in github and build an image automatically.
- Example:
   - Dockerfile for Rook service in TwoRavens: https://github.com/vjdorazio/TwoRavens/blob/master/rook/Dockerfile
   - Rook service image available on Docker Hub: https://hub.docker.com/r/rprasad7/tworavens-r-service/
   - Now any docker user can run `docker pull rprasad7/tworavens-r-service`

- Note: The D3M project has its own version of Gitlab running which is a combination of Github and Docker hub.
  - We'll need to copy the TwoRavens repository to their system and set up builds for each of our Dockerfiles
