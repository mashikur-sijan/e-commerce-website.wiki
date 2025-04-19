## Continuous Integration using GitHub Actions

Continuous integration (CI) is a software practice that requires frequently committing code to a shared repository. Committing code more often detects errors sooner and reduces the amount of code a developer needs to debug when finding the source of a mistake. Frequent code updates also make it easier to merge changes from different software development team members. This is great for developers, who can spend more time writing code and less time debugging errors or resolving merge conflicts.

When we commit code to our repository, we can continuously build and test the code to make sure that the commit doesn't introduce errors. Our tests can include code linters (which check style formatting), security checks, code coverage, functional tests, and other custom checks.

Building and testing your code requires a server. You can build and test updates locally before pushing code to a repository, or you can use a CI server that checks for new code commits in a repository.

CI using GitHub Actions offers workflows that can build the code in our repository and run our tests. Workflows can run on GitHub-hosted virtual machines or on machines that we host ourselves.

![307711096-57de391e-845c-42f7-8289-63b9478482a6](https://github.com/user-attachments/assets/b5c992d1-d8b1-41f8-8bf2-bb9b83f3f184)

We can configure our CI workflow to run when a GitHub event occurs (for example, when new code is pushed to the repository), on a set schedule, or when an external event occurs using the repository dispatch webhook.

GitHub runs CI tests and provides the results of each test in the pull request, so we can see whether the change in our branch introduces an error. When all CI tests in a workflow pass, the changes we pushed are ready to be reviewed by a team member or merged. When a test fails, one of our changes may have caused the failure.

![307711167-661e29c8-7461-48e2-b083-e7763af02183](https://github.com/user-attachments/assets/2585fb2d-ea3b-423f-a800-3973278cd760)

## Key advantages of using GitHub Actions for CI/CD pipelines

But first, let’s talk through some of the benefits of using GitHub Actions, because let’s be honest, there are a lot of other tools out there. Let me unpack the four big benefits that I’ve come across:

* CI/CD pipeline set-up is simple: GitHub Actions is made by and for developers, so you don’t need dedicated resources to set up and maintain your pipeline. There’s no need to manually configure and set up CI/CD. You don’t have to set up webhooks, you don’t have to buy hardware, reserve some instances out there, keep them up to date, do security patches, or spool down idle machines. You just drop one file in your repo, and it works.

* Respond to any webhook on GitHub: Since GitHub Actions is fully integrated with GitHub, you can set any webhook as an event trigger for an automation or CI/CD pipeline. This includes things like pull requests, issues, and comments, but it also includes webhooks from any app you have integrated into your GitHub repository. Let’s say you’re going to use any one of the many tools that are out there to run part of your development pipeline. With GitHub Actions, you can trigger CI/CD workflows and pipelines from webhooks from these apps (even something simple, like a chat app message, if you’ve integrated your chat app into your GitHub repository, of course).

* Community-powered, reusable workflows: You can share your workflows publicly with the wider GitHub community or access pre-built CI/CD workflows in the GitHub Marketplace (there are more than 11,000 available actions!). Did I mention every action is reusable just by referencing its name? Yes, that too.

* Support for any platform, any language, and any cloud: GitHub Actions is platform agnostic, language agnostic, and cloud agnostic. That means you can use it with whatever technology you choose.

## How to build a CI/CD pipeline with GitHub Actions

Be clear about what a CI/CD pipeline is and should do. This is a simple note, but important. A CI pipeline runs when code changes and should make sure all of our changes work with the rest of the code when it’s integrated. It should also compile our code, run tests, and check that it’s functional. A CD pipeline goes one step further and deploys the built code into production.

![307712205-4e05fde9-bdd9-4005-85ad-e94f41a9dead](https://github.com/user-attachments/assets/648b3a8e-bb32-42ba-94ef-2a84dfa9f402)

## Step 1: Set Up GitHub Actions Workflow

## Step 2: Generate requirements.txt file

## Step 3: Commit and Push Changes

## Step 4: Monitor GitHub Actions

### References:
https://docs.github.com/en/actions/about-github-actions/about-continuous-integration-with-github-actions
https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/
https://medium.com/nimbella/ci-cd-pipeline-with-github-actions-71abd144ddb4
