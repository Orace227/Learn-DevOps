# Plan

The weeks are rough guesses for about 11 hours a week: 1 hour on weekdays and about 3 hours on each weekend day. We will correct them after topic 1. In total that is about 6 to 7 months.

If you have more time, do the "Extra" exercises in each topic instead of jumping ahead. That way we stay on the same topic and can review each other.

## Part A: Foundations

| # | Topic | You're done when | Weeks |
|---|---|---|---|
| 1 | Git and GitHub | You can work through pull requests, fix a conflict and recover lost work | 1 |
| 2 | Linux and scripting (Bash, plus a little Python or JavaScript) | You can find out why a Linux machine is slow or broken, and automate a boring task | 2-3 |
| 3 | Networking and security basics | You can explain what happens between typing a URL and seeing the page, and debug each step | 1-2 |
| 4 | Servers: SSH, systemd, Nginx | You can run a small app on a Linux VM behind Nginx, and it survives a reboot | 1-2 |

## Part B: Ship an app

| # | Topic | You're done when | Weeks |
|---|---|---|---|
| 5 | Containers: Docker and Compose | You can write a small, safe image and run an app with its database | 2 |
| 6 | CI/CD: GitHub Actions | A push tests, builds and scans the app automatically | 2 |
| 7 | Infrastructure as code and cloud basics: OpenTofu, Ansible, Floci (local AWS) | You can destroy an environment and rebuild it from code | 2-3 |
| 8 | **Project 1: a real MERN app**, deployed on a VM, with Compose, and with OpenTofu | A git push deploys it, and you can roll back a bad release | 2-3 |

## Part C: Run it at scale

| # | Topic | You're done when | Weeks |
|---|---|---|---|
| 9 | Kubernetes: kind, kubectl, Helm | You can deploy an app, break it and debug it | 3-4 |
| 10 | Monitoring: Prometheus and Grafana | An alert tells you about a problem before a user does | 1-2 |
| 11 | **Project 2: microservices**, with plain YAML, Helm, then Argo CD | You kill a pod under load and users don't notice | 3-4 |

## Part D: AI

| # | Topic | You're done when | Weeks |
|---|---|---|---|
| 12 | **Project 3: serve an LLM** with llama.cpp and vLLM | You have a table of first-token time, tokens per second and memory for each setup | 3 |

## In every topic

- **Security:** secrets, permissions and scanning are part of each topic, not a separate one at the end.
- **Teamwork:** issues, small pull requests and reviews, like in a real team.
- **Measuring:** in the projects, we load test with k6 before and after every optimization.
