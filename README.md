# Simple Kubernetes Lab App

This is a very small Node.js app used for Kubernetes beginner lab tasks.

## Run locally
node app.js

## Docker build
docker build -t kube-lab-app:v1 .

## Docker run
docker run -p 8080:8080 kube-lab-app:v1
