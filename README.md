# aws-fargate

This is a nullstone module to create an AWS Fargate cluster.
This module comes with a `deployers` IAM group that has privileges to perform deployments.

## Security & Compliance

Security scanning is graciously provided by Bridgecrew. Bridgecrew is the leading fully hosted, cloud-native solution providing continuous Terraform security and compliance.

[![Infrastructure Security](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/general)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=INFRASTRUCTURE+SECURITY)
[![CIS AWS V1.3](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/cis_aws_13)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=CIS+AWS+V1.3)
[![PCI-DSS V3.2](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/pci)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=PCI-DSS+V3.2)
[![NIST-800-53](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/nist)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=NIST-800-53)
[![ISO27001](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/iso)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=ISO27001)
[![SOC2](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/soc2)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=SOC2)
[![HIPAA](https://www.bridgecrew.cloud/badges/github/nullstone-modules/aws-fargate/hipaa)](https://www.bridgecrew.cloud/link/badge?vcs=github&fullRepo=nullstone-modules%2Faws-fargate&benchmark=HIPAA)

## Inputs

- `enable_container_insights: bool` (default `true`)
  - Turns CloudWatch Container Insights on or off for the cluster. Container Insights publishes per-service CPU, memory, network, and storage metrics to `ECS/ContainerInsights`, billed as CloudWatch custom metrics (roughly 15 per service plus cluster-level metrics). Set to `false` to stop the charge; apps then chart from the free `AWS/ECS` metrics where they can.

- `executions_retention_in_days: number` (default `30`)
  - Days to keep ECS task state-change events. Sets how far back Nullstone shows task-app execution history.

## Outputs

- `container_insights_enabled: bool`
  - Whether Container Insights is enabled on the cluster. Apps use it to pick the CloudWatch metrics namespace to chart from.

- `executions_log_group_name: string`
  - CloudWatch log group holding ECS task state-change events for the cluster.

- `cluster_arn: string`
  - AWS ARN of Fargate cluster

- `cluster_name: string`
  - Name of Fargate cluster

- `deployers_name: string`
  - Name of the deployers IAM Group that is allowed to deploy to the Fargate cluster.
