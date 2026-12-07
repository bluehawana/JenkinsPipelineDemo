# Jenkins pipeline demo

A minimal declarative Jenkins pipeline, written as an exercise (2024) to practise setting up a Jenkins job from a repository.

The [Jenkinsfile](Jenkinsfile) defines six stages (Hello, Deploy, Integrate, Test, Deliver, Release) on any agent. Each stage only prints a message; the comments mark where real build, test and deployment steps would go.

## Running

In Jenkins, create a Pipeline job, choose "Pipeline script from SCM", and point it at this repository.
