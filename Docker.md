Client
- $ docker build -t japps-client .
- $ docker run -v ${PWD}:/app -v /app/node_modules -p 4201:4200 --rm japps-client
- $ docker container ls (grab the container's name)
- $ docker stop upbeat_poitras (paste the container's name)

Server
- $ docker build -t japps-server .
- $ docker run -v ${PWD}:/app -v /app/node_modules -p 4201:4200 --rm japps-server
- $ docker container ls (grab the container's name)
- $ docker stop upbeat_poitras (paste the container's name)

DB
TBA