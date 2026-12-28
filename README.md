# vprofile-aws-cicd

**CI/CD on AWS with CodePipeline**

A fully AWS-native CI/CD pipeline that analyses, builds and deploys vProfile to Elastic Beanstalk on every commit.

```mermaid
flowchart LR
    repo[CodeCommit] --> sonar[CodeBuild: tests, Checkstyle, SonarCloud + quality gate]
    sonar --> build[CodeBuild: build WAR with CodeArtifact]
    build --> deploy[Deploy to Elastic Beanstalk]
    deploy --> rds[(RDS MySQL)]
    ssm[Parameter Store] -.->|DB endpoint and credentials| build
```

## What I set up

- **Elastic Beanstalk** environment for Tomcat and an **RDS** MySQL database, initialised with the app's schema
- **CodeCommit** repository with SSH access (`aws-files/ssh_config_file`)
- **CodeArtifact** as the Maven repository, wired in through `settings.xml`
- **CodeBuild** projects:
  - `sonar_buildspec.yml`: unit tests, Checkstyle and a SonarCloud scan, failing the build if the quality gate fails
  - `build_buildspec.yml` / `buildAndRelease_buildspec.yml`: fetch the database settings from **Systems Manager Parameter Store**, write them into `application.properties`, and build the WAR
- **CodePipeline** that runs source, test, build and deploy to Beanstalk in order, triggered by each commit

## The application

vProfile is a multi-tier Java web app: Spring MVC, Spring Security and JPA on **Tomcat**, with **MySQL** for data, **Memcached** for caching and **RabbitMQ** for messaging. It builds with Maven into `target/vprofile-v2.war`.

## Files

```text
aws-files/sonar_buildspec.yml            Tests and code analysis
aws-files/build_buildspec.yml            Build the WAR
aws-files/buildAndRelease_buildspec.yml  Build with database settings from Parameter Store
aws-files/buildAndStore_buildspec.yml    Build and store the artifact
aws-files/win_buildspec.yml              Windows build variant
settings.xml                             Maven settings for CodeArtifact
```

## Credit

I built this project while following Imran Teli's **Decoding DevOps** course on Udemy. The vProfile application and the starting scripts come from the course's [vprofile-project](https://github.com/hkhcoder/vprofile-project) repository (branch `cd-aws`).
