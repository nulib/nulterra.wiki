### If you're _supposed_ to have access to this repository's wiki, then
# Welcome to the nulterra wiki!
### Otherwise, kindly take a long walk off a short pier, or disapparate, or something...
- [Terraforming NUL (nulterra README)](https://github.com/nulib/nulterra)
- [Walkthrough (Initial Terraform Configuration)](https://github.com/nulib/nulterra/wiki/Walkthrough)
- [Top level overview of the TF environment](https://github.com/nulib/nulterra/wiki/Top-level-overview-of-the-TF-environment)
- Changes in terraform are done using GIT mostly following [Git-Practices](https://github.com/nulib/repodev_planning_and_docs/wiki/Git-Practices)
- as a general rule there should be three environments:
  - stack-p (master)
  - stack-s (staging)
  - sandbox (historically named xyzzy)
- Workflow:
  - New features should be branched off of staging.  
  - Developer makes changes and tests in sandbox, if necessary, then submits a PR.
  - A reviewer reviews and merges the PR into staging.  
  - In staging there is QA with other DEVS and other users.
  - If the above QA is successful, someone makes a PR and then those changes, once approved, are merged in into master.
  - After each stage, a 'terraform apply' is executed in the corresponding environment, and stakeholders sign off.
- Sandbox: Each person can play in a different region 
  - mbklein us-east-1
  - jrb us-east-2
  - Alice T => Oregon & Ireland
  - d-venckus: Canada (Central)

OLDER DOCS:
Migrating between a CloudFormation stack and a Terraform stack [[https://github.com/nulib/nulterra/wiki/Migrating-between-a-CloudFormation-stack-and-a-Terraform-stack]]
