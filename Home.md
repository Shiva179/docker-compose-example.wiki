# Welcome to the docker-compose-example wiki!

## Docker file for frontend
```
FROM node:16-slim

WORKDIR /usr/src/frontend

COPY ./package.json ./
COPY ./yarn.lock ./

RUN yarn install

COPY . .

EXPOSE 3000

CMD [ "yarn", "start" ]
```
## Docker file for backend
```
FROM node:16-slim

RUN apt-get update
RUN apt-get install -y curl
RUN apt-get update && apt-get install -y --no-install-recommends \
    python2 

RUN curl https://dl.google.com/dl/cloudsdk/release/google-cloud-sdk.tar.gz > /tmp/google-cloud-sdk.tar.gz
RUN mkdir -p /usr/local/gcloud
RUN tar -C /usr/local/gcloud -xvf /tmp/google-cloud-sdk.tar.gz
RUN /usr/local/gcloud/google-cloud-sdk/install.sh
COPY <key>.json /home/root/
RUN /usr/local/gcloud/google-cloud-sdk/bin/gcloud auth activate-service-account --key-file=/home/root/<key>.json
RUN curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
RUN chmod 700 get_helm.sh
RUN ./get_helm.sh
RUN chmod 700 get_helm.sh
RUN helm repo add stable https://charts.helm.sh/stable
RUN curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
RUN chmod +x ./kubectl
RUN mv ./kubectl /usr/local/bin
RUN /usr/local/gcloud/google-cloud-sdk/bin/gcloud container clusters get-credentials <cluster-name> --zone us-central1-c --project <ProjectID>

WORKDIR /usr/src/backend

COPY ./package.json ./
COPY ./package-lock.json ./

RUN npm install

COPY . .

EXPOSE 5001

CMD ["index.js"]
```
## Docker compose file
```
version: "3"
services:
  frontend:
    build: ./frontend
    image: frontend
    stdin_open: true
    ports: 
      - "3000:3000"
    networks:
      - app
  backend:
    build: ./backend
    image: backend
    ports:
      - "5001:5001"
    networks:
      - app
    depends_on:
      - mongo
  mongo:
    image: mongo:4.2
    ports:
      - "27018:27017"
    networks:
      - app
    volumes:
      - mongo-data:/data/db
networks:
  app:
    driver: bridge
volumes:
  mongo-data:
    driver: local
```