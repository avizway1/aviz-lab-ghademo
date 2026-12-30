# GitHub Actions: the class workflows

The workflows from the GitHub Actions classes of [Aviz Academy](https://avizacademy.com), with the same names and numbers as in the class. The *DevOps Handbook* explains each one, with pictures, in Chapters 29 to 34.

## How to use it

Make a repository of your own and add the files one after the other, as the book does. Then only the workflow that you are learning starts.

You can also fork this repository. But many of these workflows start on every push. In your fork, switch off the ones that you do not need:

```bash
gh workflow list
gh workflow disable 11-deployto-ec2.yml
```

## The class files

| File | What it shows | Lab | Starts by |
|---|---|---|---|
| `01-firstflow.yaml` | The first workflow | 29-A | Push, pull request, clock, by hand |
| `02-multijobs.yaml` | Two jobs | 29-B | Push |
| `03-multi-job-condition.yaml` | A job only for `main` | 29-C | Push |
| `04-marketplace.yaml` | Actions from the Marketplace | 30-A | Push |
| `05-matrix-method.yaml` | One job, four versions | 30-B | Push |
| `06-matrix-v-os.yaml` | Versions and systems | 30-C | Push |
| `07-variables.yaml` | Variables, contexts, a secret | 30-D | By hand |
| `08-selfhosted.yaml` | Your own runner on EC2 | 31-A | Push |
| `09-OIDC-Demo.yaml` | Into AWS without a key | 32-A | Push, by hand |
| `10-input-s3-bucket.yaml` | Ask for a name, make a bucket | 32-B | By hand |
| `11-deployto-ec2.yml` | Copy a page to an EC2 server | 32-C | Push |
| `12-mappings.yaml` | An order for the jobs, and a choice | 32-D | By hand |
| `13-docker-build-push.yaml` | An image for Docker Hub | 33-A | Push to `main`, by hand |
| `14-build-deploy-ecr.yaml` | An image for Amazon ECR | 33-B | Push to `main`, by hand |
| `15-Secrets-scan.yaml` | Gitleaks: look for secrets | 34-A | Push, pull request, clock, by hand |
| `16-dependency-scan.yaml` | pip-audit: known holes in packages | 34-B | Push, pull request, clock, by hand |
| `17-imagescan-trivy.yaml` | Trivy: known holes in the image | 34-C | After 13, by hand |
| `18-codequality.yaml` | Style, tests, dangerous code | 34-D | Push, pull request, clock, by hand |
| `19-sonarcloud.yml` | SonarCloud | Chapter 34 | Push to `main`, pull request |

**File 08 is not in `.github/workflows` here.** It lies in the folder `for-a-private-repository`, because your own runner does not belong to a public repository. Chapter 31 says why.

The two big examples have repositories of their own:

- [aviz-lab-todo](https://github.com/avizway1/aviz-lab-todo): from a push to Amazon ECS (`ecs-capstone.yaml`, Lab 33-C)
- [aviz-lab-eksdemo](https://github.com/avizway1/aviz-lab-eksdemo): five services on Amazon EKS (`ci-cd.yml`, Chapter 35)

## Extra examples of the book

| File | What it shows |
|---|---|
| `20-check-page.yaml` | A check before a merge |
| `21-pinned-action.yaml` | An action pinned to one commit |
| `22-matrix-choices.yaml` | Choices in a matrix |
| `23-step-to-step.yaml` | A value from step to step, and from job to job |
| `24-text-from-others.yaml` | Text that a stranger typed |
| `25-image-scan-ecr.yaml` | The Trivy scan for Amazon ECR |

## What they need

| Kind | Name | For |
|---|---|---|
| Secret | `MY_PASSWORD` | 07. Any invented word |
| Secret | `AWS_ROLE_ARN` | 09, 10, 14, 25. The ARN of a role that trusts your repository |
| Secret | `EC2_SSH_KEY`, `EC2_HOST` | 11. The key and the address of a lab server |
| Secret | `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | 13, 17. A token, never your password |
| Secret | `SONAR_TOKEN` | 19 |
| Variable | `PROJECT_NAME` | 07 |
| Variable | `EC2_USER_NAME` | 11. For Amazon Linux `ec2-user` |
| Variable | `AWS_REGION` | 09, 10, 14, 25. For example `ap-south-1` |

The programs are `app.js` (Node.js), `index.html` (a page) and `python-app` (a small Flask app with a Dockerfile and tests).

## A key in the history

One commit has a key for a payment test. It is made up and never opened anything. It shows that a deleted file stays in the history (Lab 34-A).
