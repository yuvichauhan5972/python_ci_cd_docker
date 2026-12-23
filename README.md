# Python EC2 Docker Project

A minimal Python-only console application deployed to an Ubuntu EC2 instance using Docker and GitHub Actions.

## Files
- `app.py`: Python application
- `Dockerfile`: Builds the Python Docker image
- `requirements.txt`: Empty; the project uses only Python standard-library modules
- `.github/workflows/deploy.yml`: Deploys on pushes to `main`

## EC2 prerequisites
Install Docker and rsync on the EC2 Ubuntu instance:

```bash
sudo apt update
sudo apt install docker.io rsync -y
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
```

Reconnect after adding the `ubuntu` user to the Docker group.

The EC2 security group must allow SSH (port 22) from the GitHub-hosted runner. For a learning setup, you may temporarily allow SSH from `0.0.0.0/0`, but restrict it to trusted IP ranges where possible.

## GitHub repository secrets
Add these repository Actions secrets:
- `EC2_HOST`: EC2 public IPv4 address or DNS name
- `EC2_SSH_KEY`: Full contents of the private SSH key corresponding to the EC2 instance key pair

The EC2 instance must have the matching public key in `~ubuntu/.ssh/authorized_keys`.

## Local Docker test
```bash
docker build -t python-project .
docker run -d --name python-app python-project
docker logs python-app
docker stop python-app
docker rm python-app
```

## Deploy
Push this project to the `main` branch. GitHub Actions will copy the files to `~/python-project` on EC2, build the image, and recreate the container.

Check on EC2:
```bash
docker ps
docker logs python-app
```

This is a console application, not a website. It does not need an inbound HTTP port.
