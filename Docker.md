Client
- $ docker build -t japps-client .
- $ docker run -v ${PWD}:/app -v /app/node_modules -p 4201:4200 --rm japps-client

Server

DB