# CI/CD Pipeline Automation – IBM Final Project

A hands-on CI/CD project completed as part of IBM's **CI/CD Tools and Practices** course on Coursera.

Using an IBM Skills Network starter template, this project explores automated code quality checks, unit testing, container image building, and application deployment using GitHub Actions, Tekton, and OpenShift.

> **Learning project:** This repository is based on the IBM Skills Network course-provided starter template. It is part of my hands-on learning journey in DevOps and software delivery automation.

## Project Overview

The application is a Python Flask-based **Hit Counter Service** that provides REST API endpoints for creating, reading, updating, listing, and deleting counters.

The repository includes CI/CD configurations that demonstrate how automated workflows can help maintain code quality, execute tests, build container images, and deploy applications.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.9 | Application development |
| Flask | REST API framework |
| Git & GitHub | Version control and source code management |
| GitHub Actions | Continuous integration workflow |
| Tekton | CI/CD pipeline orchestration |
| OpenShift | Container platform and deployment environment |
| Docker | Container image definition |
| Buildah | Container image building |
| Flake8 | Python code linting |
| Nose | Automated unit testing |
| Gunicorn | Python application server |

## CI/CD Workflow

### 1. GitHub Actions

The repository includes a GitHub Actions workflow configured to run when code is pushed or a pull request targets the `main` branch.

The workflow includes:

1. Checking out the repository.
2. Installing Python dependencies.
3. Running Flake8 code quality checks.
4. Executing automated unit tests using Nose.

Workflow configuration: [`.github/workflows/workflow.yml`](.github/workflows/workflow.yml)

### 2. Tekton Pipeline on OpenShift

The project also includes Tekton pipeline resources used in the OpenShift lab environment.

The pipeline is organized into the following stages:

```text
cleanup
   |
git-clone
   |
flake8
   |
nose
   |
buildah
   |
deploy
```

| Pipeline Task | Description |
|---|---|
| `cleanup` | Cleans the pipeline workspace |
| `git-clone` | Retrieves the project source code |
| `flake8` | Performs Python code quality checks |
| `nose` | Runs automated unit tests |
| `buildah` | Builds the application container image |
| `deploy` | Handles application deployment to OpenShift |

Pipeline task configuration: [`.tekton/tasks.yml`](.tekton/tasks.yml)

## Application Features

The Flask application provides the following REST API endpoints:

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Returns service information |
| GET | `/health` | Checks application health |
| GET | `/counters` | Lists all counters |
| POST | `/counters/{name}` | Creates a new counter |
| GET | `/counters/{name}` | Retrieves a counter |
| PUT | `/counters/{name}` | Increments a counter |
| DELETE | `/counters/{name}` | Deletes a counter |

## Project Screenshots

The following screenshots document my work in the IBM Skills Network OpenShift lab environment.

### 1. OpenShift Pipeline Configuration

The Tekton pipeline displays the stages configured for the CI/CD workflow, from workspace cleanup and source retrieval to container image building and deployment.

![OpenShift Pipeline Configuration](docs/oc-pipelines-app-final.png)

### 2. Pipeline Execution

Screenshot documenting the pipeline execution and its displayed status in the OpenShift environment.

![OpenShift Pipeline Execution](docs/oc-pipelines-app-green.png)

### 3. Application Logs

The OpenShift application pod logs show Gunicorn starting successfully, listening on port `8000`, and reporting that the Flask service is running.

![OpenShift Application Logs](docs/oc-pipelines-app-logs.png)

## Running the Project Locally

### Prerequisites

- Python 3.9
- Git
- pip

### 1. Clone the repository

```bash
git clone https://github.com/codewithgaf/ci-cd-final-project.git
cd ci-cd-final-project
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip wheel
pip install -r requirements.txt
```

### 4. Run automated tests

```bash
nosetests -v --with-spec --spec-color
```

### 5. Start the application

```bash
gunicorn --bind 0.0.0.0:8000 service:app
```

Open the following address in your browser:

`http://localhost:8000`

## What I Learned

Through this project, I gained practical exposure to:

- Understanding continuous integration and continuous delivery concepts.
- Configuring GitHub Actions workflows.
- Automating Python code quality checks using Flake8.
- Executing unit tests using Nose.
- Working with Tekton tasks and pipeline orchestration.
- Building container images using Buildah.
- Working with OpenShift deployment environments.
- Monitoring application logs and verifying application startup.
- Understanding how automated testing and containerization fit into a software delivery workflow.

## Acknowledgments

This project was completed as part of IBM's **CI/CD Tools and Practices** course on Coursera.

The original starter repository and learning materials were provided by **IBM Skills Network**. Credit goes to IBM Skills Network for the course template and educational resources.

## Author

**Gafour Panolong**

- GitHub: [@codewithgaf](https://github.com/codewithgaf)
- LinkedIn: [Gafour Panolong](https://www.linkedin.com/in/gafourpanolong/)

## License

This project retains the Apache License 2.0 included with the original starter repository. See the [LICENSE](LICENSE) file for details.