# Jenkins Remoting Project

Jenkins controller and a Docker agent, connected using Jenkins remoting.
Built as part of my Horizon TechX DevOps internship tasks.

## Setup
docker run -d --name jenkins -p 8081:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

Then unlock Jenkins, install suggested plugins, create an admin user,
add a Permanent Agent named docker-agent with label docker, and connect it:

docker run -d --name jenkins-agent --network host jenkins/inbound-agent:latest -url http://localhost:8081/ -secret <agent-secret> -name docker-agent

## What I learned
- Jenkins controller is the manager, agents are workers
- Remoting is how the agent connects to the controller
- The agent secret proves the agent is allowed to connect
- A job restricted to label docker runs on the agent, not the controller
