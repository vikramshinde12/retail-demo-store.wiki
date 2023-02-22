# Welcome to the retail-demo-store wiki!

Main purpose of this repo is to create end-2-end Retail Demo Store in Google Cloud Project 

Day Description
1. Created a sample frontend service
2. Deployed on Kubernetes
3. Create a cloud armor rules using Terraform
4. Created a backend config to apply security policy
5. GitHub Actions to add python CI and Terraform CI
 - Python CI: Checks Python linting, formatting and Type checking using flake8, black, mypy and pycodestyle
 - Terraform CI: Checks Terraform format and validates
6. Created monorepo
   - Multiple microservices will be created in single repo
   - The Build pipeline will trigger for the service which has changes.
7. Added Slack Integration to GitHub to get alerts on GitHub Actions. Ref: https://github.com/integrations/slack
8. Deploy to GKE using Github Actions. 
9. Added Codecoverage [![codecov](https://codecov.io/gh/vikramshinde12/retail-demo-store/branch/RDS-12_codecov/graph/badge.svg?token=aKq85ZWS4D)](https://codecov.io/gh/vikramshinde12/retail-demo-store) 
10. Added performance test using k6.