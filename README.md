# Start Jenkins Docker

docker-compose up -d

# Check Logs

docker-compose logs -f jenkins

# Get the initial admin password

docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword