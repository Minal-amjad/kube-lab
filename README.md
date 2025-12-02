# Simple Kubernetes Lab App

This is a very small Node.js app used for Kubernetes beginner lab tasks.

## Run locally
node app.js

## Docker build
docker build -t kube-lab-app .

## Docker run
docker run -p 3000:3000 kube-lab-app
