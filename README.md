**Project Overview**

This project demonstrates an automated CI/CD pipeline for deploying a React application using Jenkins and Docker.

**Technologies used**
Frontend -- React
Web Server --  Nginx
Containerization -- Docker
CI/CD -- Jenkins
Image Registry -- Docker Hub
Version Control -- Git & GitHub

**Local Development setup**

# clone the repo
git clone https://github.com/mtselvan8/kanban-dashboard
cd kanban-dashboard
# Install dependencies
npm install
# Run the dev environment
npm run dev -- here the app will run on port **5173**

**Docker Multistage file**
# STAGE--1 
used node.js
work directory - /kanban
installs dependencies using npm
build application by using npm run build
the built files will store in /dist and then copy to /kanban
# STAGE--2
used nginx
copied the generated /dist file to nginx web directory (/usr/share/nginx/html/)
App will be accessible via nginx

# Manual docker deployment 
docker build -t kanban-dashboard .  -- for build image
docker run -d -p 80:8080 --name kanban-dash kanban-dashboard -- For run the container  #host port--80 container port--8080
docker ps -- for checking the container is running or not
curl -I http://localhost:80 -- For checking the working status

**Jenkins CI/CD Pipeline**
# Pipeline flow

GitHub checkout ----> Docker build ----> Image tagging ----> Push image to docker hub ----> pull image on server ----> 

Deployment ---->Health check




