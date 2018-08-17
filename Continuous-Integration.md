We have continuous integration builds for all the Vert.x components on [CloudBees](https://vertx.ci.cloudbees.com/view/vert.x-3/) 

## CI Requirements

- must have
  - Docker services
  - notion of organization and roles
  - SNAPSHOT deployment
  - multiple JDK
  - public build log
  - status badges
  - dashboard page or ability to easily create one
  - notifications
  - asymmetric secret encryption for env variables and/or files
- nice to have
  - job orchestration
  - local building locally for troubleshooting purpose
  - other OS
- differentiators
  - build limits and concurrency
  - compute power

## Candidates

- Travis
- Appveyor
- Codeship
- Circle CI
- Semaphore