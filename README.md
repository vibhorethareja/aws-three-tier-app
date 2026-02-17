# AWS Flask App on EC2 (Phase 1)

Simple Flask application deployed on an AWS EC2 Ubuntu instance behind Nginx.

## Tech Stack
- AWS EC2 (Ubuntu)
- Python 3, Flask
- Nginx

## How to run locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py

## App will be available at http://127.0.0.1:5000.

## Deployment on AWS

- Ubuntu 22.04 EC2 instance in eu-central-1
- Python virtual environment for Flask app
- Nginx reverse proxy on port 80 forwarding to Flask on port 5000
- Security group: SSH (22) from my IP, HTTP (80) from 0.0.0.0/0
