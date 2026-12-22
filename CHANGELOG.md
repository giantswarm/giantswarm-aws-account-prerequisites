# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [8.9.0] - 2026-12-22

### Added

- Allow the CAPA controller to manage EKS access entries and their access policies, which CAPA needs for clusters with authentication mode `API_AND_CONFIG_MAP` or `API`. Without this CAPA stops reconciling those clusters with `AccessDeniedException ... eks:ListAccessEntries`, so they get no OIDC provider and no add-on updates.

## [8.8.0] - 2026-11-12

### Fixed

- Stop the `service-quotas` module from requesting quota values below the current quota. Once a quota was raised above the configured value, for example by AWS or a manual request, every apply failed with `IllegalArgumentException: You must provide a quota value greater than the current quota value`.

## [8.7.0] - 2026-11-09

### Added

- Allow Crossplane to manage the `giantswarm-*-oneonone-backup` S3 buckets (the same actions as the observability buckets), for the database backups of oneonone. Without this the `Bucket` managed resource stays `Synced=False` with `AccessDenied ... s3:CreateBucket`, and `ClusterCrossplaneResourcesNotReady` pages.

### Changed

- Use inline IAM policies instead of managed policies for the `GiantSwarmAdmin`, `GiantSwarmReadOnly`, and Crossplane roles, to try if the roles can then be destroyed completely with Tofu when cleaning up the last remainders of an AWS account, without needing the customer to delete the rest. The managed policies stay attached for now, so the roles never lose permissions during the switch, and a later release deletes them. The CAPA controller role keeps its managed policies since together they exceed the size limit for inline policies of a role.

## [8.6.3] - 2026-10-23

### Added

- Allow Crossplane to manage the `giantswarm-*-support-portal` S3 buckets (the same actions as the observability buckets): the Giant Swarm Support Portal's attachments bucket `giantswarm-gazelle-support-portal`, provisioned through Crossplane on gazelle (giantswarm/workload-clusters-fleet#2262). Without this the `Bucket` managed resource stays `Synced=False` with `AccessDenied ... s3:CreateBucket`, and `ClusterCrossplaneResourcesNotReady` pages.

## [8.6.2] - 2026-10-19

### Added

- Allow Crossplane to remove tags from ACM certificates (`acm:RemoveTagsFromCertificate`). Without it, the IRSA CloudFront certificates of `crossplane-fn-irsa` stay `Synced=False` with `AccessDeniedException` whenever the live certificate has tags missing from the managed resource's spec.

## [8.6.1] - 2026-10-13

### Fixed

- Allow `GiantSwarmAdmin` to attach and detach managed policies on the `*-capa-controller` and `*-crossplane` IAM users

## [8.6.0] - 2026-10-10

### Added

- Allow Crossplane to create EC2 network interfaces (`ec2:CreateNetworkInterface`). EFS `CreateMountTarget` creates a network interface in the mount target's subnet and [requires this action](https://docs.aws.amazon.com/efs/latest/ug/API_CreateMountTarget.html) next to `ec2:DescribeSubnets` and `ec2:DescribeNetworkInterfaces`, which the role already has. Without it an EFS `MountTarget` managed resource stays `Synced=False` with `AccessDeniedException` although its file system is created (read-write-many volumes of the Agent Platform, giantswarm/agent-platform#887).

## [8.5.1] - 2026-10-08

### Changed

- Forget the `GiantSwarmReadOnly` IAM role, policy, and policy attachment instead of destroying them, like `GiantSwarmAdmin`. `aws-account-setup` plans with this role, so destroying it broke the plans of a customer whose accounts were being removed. The `read-role` module now requires OpenTofu 1.12.0 or newer.

## [8.5.0] - 2026-10-08

### Changed

- Forget the `GiantSwarmAdmin` IAM role, policy, and policy attachment instead of failing on destroy (OpenTofu `lifecycle.destroy = false` instead of `prevent_destroy`). Removing an AWS account from management no longer fails, and the role stays usable until it is deleted manually. The `admin-role` module now requires OpenTofu 1.12.0 or newer.

## [8.4.0] - 2026-09-12

### Added

- Allow Crossplane to manage the `giantswarm-*-substrate` S3 buckets (the same actions as the observability buckets): Agent Substrate's snapshot store, provisioned through Crossplane by the `agent-platform-connectivity` chart (giantswarm/agent-platform#411).

## [8.3.0] - 2026-09-07

### Added

- Allow Crossplane to manage the `giantswarm-*-kagent-pg` S3 buckets (the same actions as the observability buckets): the Agent Platform's CloudNativePG cluster `kagent-pg` backs up to a bucket of that name, provisioned through Crossplane by the `agent-platform-connectivity` chart. Without this the `Bucket` managed resource stays `Synced=False` with `AccessDenied ... s3:CreateBucket`.

## [8.2.2] - 2026-07-16

### Changed

- Decrease "Maximum number of resolver endpoints per AWS Region" default service quota request to 50 which is the auto-approve maximum
- Remove service quota "Launch configurations per region" since it's not used and deprecated at AWS (we use launch templates which have high default limits)

## [8.2.1] - 2026-06-02

### Added

- Add efs-csi-driver related permissions to Crossplane policy

## [8.2.0] - 2026-05-20

### Added

- Trust Giant Swarm automation roles that handle changes to customer accounts through GitHub pull requests / actions

## [8.1.0] - 2026-05-18

### Added

- Add `trust_full_root_account` variable (default `true`) to `admin-role` and `read-role` modules to allow opting into the stricter trust model that only trusts the `GiantSwarmCustomerAccess*` IAM roles.

### Fixed

- Add `s3:DeleteBucketPolicy` permission for Crossplane wherever creation of such policies was allowed. This is to support deletion/replacement.

## [8.0.0] - 2026-04-15

### Added

- Trust new intermediary `GiantSwarmCustomerAccessAdmin` and `GiantSwarmCustomerAccessReadOnly` IAM roles which will become the exclusive way of accessing customer accounts after migration

### Fixed

- Fix incorrect IAM permission `cloudwatch:DeleteMetricFilter` to `logs:DeleteMetricFilter` in admin role

## [7.7.0] - 2026-03-03

### Added

- Add `additional_policies` and `additional_policies_arns` support to the crossplane module

## [7.6.4] - 2026-03-02

### Added

- Add `ec2:*NetworkInterface*` permissions to the Crossplane policy for objects like `securitygroup.ec2.aws.upbound.io`

## [7.6.3] - 2026-02-26

### Added

- Add `elasticfilesystem:*` permissions to the Crossplane policy for EFS support

## [7.6.2] - 2026-02-24

### Fixed

- Add `iam:UpdateAssumeRolePolicy` on crossplane role policy

## [7.6.1] - 2026-02-17

### Fixed

- Add `ec2:CreateTags` on crossplane role policy

## [7.6.0] - 2026-02-09

### Fixed

- Add `iam:UntagInstanceProfile` permission for Crossplane in order to update node instance profiles

## [7.5.0] - 2026-02-02

### Added

- Add tag-based AWS resource retrieval permission `tag:GetResources` (speeds up AWS Console and can be helpful to find cluster-related resources)
- Add S3 permissions to manage Observability Buckets via Crossplane.

### Fixed

- Add `iam:PassRole` and `iam:TagInstanceProfile` Crossplane permissions to reconcile control-plane and worker instance profiles

## [7.4.0] - 2026-01-08

### Added

- Allow editing and deleting Giant Swarm vintage CloudFormation stacks
- Add module to separate Crossplane permissions into its own IAM role and policies, to be used with a new, separate IAM user per installation
- Add `iam:GetOpenIDConnectProvider` and `iam:ListAttachedRolePolicies` permission to Crossplane policy so it can observe certain resources
- Add Route53 permissions for `crossplane-fn-irsa`

## [7.3.0] - 2025-12-02

### Added

- Add module for applying default service quotas.

## [7.2.0] - 2025-11-28

### Added

- Add permissions to read service quotas to read role
- Add permissions to additionally manage service quotas to admin role

## [7.1.2] - 2025-11-28

### Fixed

- Change partition to wildcard in ARN in Crossplane policy.

## [7.1.1] - 2025-11-11

### Added

- Add permissions to access EKS to admin and readonly roles

## [7.1.0] - 2025-10-29

### Added

- Added permissions to the Crossplane policy to be able to manage the instance profiles that will be used for the nodes in the clusters.

## [7.0.1] - 2025-10-22

### Changed

- Limit some of the `GiantSwarmAdmin` role permissions
- Update documentation

## [7.0.0] - 2025-10-21

### Changed

- Ensure exclusivity of attached policies and inline policies to the GiantSwarmAdmin, GiantSwarmReadOnly and the CAPA controller IAM roles. Any additional policies not defined in the Tofu configuration will be automatically removed on each apply.

## [6.0.0] - 2025-10-01

### Changed

- Deny write/modify VPC-related permissions for the GiantSwarmAdmin role in bring-your-own-vpc scenarios.

### Added

- Added onboarding documentation

## [5.6.0] - 2025-09-23

### Added

- Add `cloudfront:ListCloudFrontOriginAccessIdentities` permission to the mc-bootstrap policy to be able to clean up cloudfront origin access identities.

## [5.5.1] - 2025-08-28

### Fixed

- Specify looser version requirements for the AWS provider.

## [5.5.0] - 2025-06-23

### Added

- Add GiantSwarmReadOnly role for tasks that do not need write privileges.

## [5.4.1] - 2025-06-05

### Changed

- Add IRSA service account to trust policy.

## [5.4.0] - 2025-06-05

### Changed

- Give `acm:ListTagsForCertificate` and `acm:DeleteCertificate` permissions to mc-bootstrap policy so it can clean up ACM certificates.
- Add S3, ACM and Cloudfront permissions to manage IRSA via Crossplane.

## [5.3.0] - 2025-04-29

### Fixed

- Give `iam:ListRoles` permission to the capa-controller-role role, needed for mc-bootstrap clean up.

## [5.2.0] - 2025-03-25

### Added

- Allow to override the principal ARN to assume the capa controller role.

### Changed

- Add support for removing IAM permissions from the capa controller role when EKS support is not required.
- Add support for removing IAM permissions from the capa controller role when resolver rules support is not required.
- Instead of using `iam:*` for capa-iam-operator, specify precisely what it needs.

## [5.1.0] - 2025-02-20

### Added

- Add `directconnect:*` permissions to admin role.
- Add `cloudtrail:*` permissions to admin role.
- Add `iam:TagInstanceProfile`, `iam:UntagInstanceProfile`, `iam:UntagPolicy`, `iam:UntagRole` permissions to admin role.

### Changed

- Rename the `management_cluster_oidc_provider` variable of the `capa-controller-role` module to match its definition.
- Add support for attaching additional policies to the admin IAM role.
- Add `prevent_destroy = true` lifecycle attribute in GS admin IAM role and policy.

## [5.0.0] - 2025-01-14

### Changed

- Reduce setup options to only OpenTofu / Terraform

## [4.3.1] - 2024-12-18

### Changed

- Allow `iam:TagPolicy` to GS staff in order to update prerequisites IAM policies
- Avoid Terraform replacing IAM role/policies if only description field changed

## [4.3.0] - 2024-12-05

### Changed

- Add support for removing some IAM permissions from the capa controller role in BYOVPC installations.
- CAPA role CloudFormation template: switch from inline to managed policies for the CAPA IAM role.
- Add CAPA permissions for ASG lifecycle hooks
- Add support for AWS China
- Add support for custom GS staff account

## [4.2.0] - 2024-09-04

### Changed

- Add support for Crossplane usage on the CAPA controller role
- Add ability to import existing IAM resources into Terraform state for the CAPA controller role

### Fixed

- Fixed terraform file to use correct GiantSwarm root account for the user that will assume the capa-controller role.

## [4.1.0] - 2024-08-20

### Added

- For cluster cleanup purposes, add the permissions `s3:GetBucketTagging` and `s3:ListAllMyBuckets` in order to scan for buckets owned by a management/workload cluster. Those buckets may not have a fixed name pattern (e.g. include AWS region or other dynamic string) and therefore searching by "owned" tag allows us to find and delete all such resources.
- For cluster cleanup purposes, tag all IAM roles and policies with the installation name, so they are easily identifiable during cleanup / teardown.
- Add `ec2:ReplaceRoute` permissions to the CAPA controller role.
- Add `ec2:DescribeDhcpOptions` permissions to the CAPA controller role, required by CAPA releases >= `v2.4.0`.

## [4.0.0] - 2024-07-15

### Added

- Add `iam:ListRoleTags` and `iam:UntagRole` permissions to the AWS operator role.
- CAPA: add new `mc-bootstrap` policy to `capa-controller` role.
- Add IAM policy for use with Crossplane AWS provider. The initial permissions are meant to be used with Cilium ENI mode.
- CAPA: add `autoscaling:CancelInstanceRefresh` permission (needed for `AWSMachinePool` reconciler [improvement](https://github.com/giantswarm/cluster-api-provider-aws/pull/598))
- Create a CloudFormation stack to manage the IAM policies and roles.

### Changed

- Use a setup script to automate CAPA controller commands.

### Removed

- Remove vintage setup instructions.

## [3.4.0] - 2024-01-16

### Changed

- Add S3 permission for CAPA polices in order to run on Flatcar.
- Remove non-existent IAM actions.

### Added

- Add `s3:PutBucketOwnershipControls` to irsa policy. Needed because of [this change](https://github.com/giantswarm/irsa-operator/commit/2437798672c74cfae15162a561629c6565dbee41) in irsa-operator
- Add `"ec2:DescribeInstanceTypes"` to the CAPA controller policy, as it's required by newest CAPA releases.
- Add EKS permissions for managed node pools, encryption/identity provider configs, CIDR blocks, KMS.
- CAPA: add `s3:GetObject` permission for CAPA (needed for new [S3 object cleanup feature](https://github.com/kubernetes-sigs/cluster-api-provider-aws/pull/4667))

## [3.3.0] - 2023-05-11

### Changed

- Add Workload cluster AWS account id to `sqs` and `events` IAM permission.

## [3.2.0] - 2023-04-27

### Added

- Add SQS permission for NodeTerminationHandler/Karpenter.
- Add Events permissions for NodeTerminationHandler/Karpenter.
- Add ssm:GetParameter for NodeTerminationHandler/Karpenter.

## [3.1.0] - 2023-04-27

### Added

- Add s3:PutBucketOwnershipControls permissions for GiantSwarmAWSOperator.


## [3.0.0] - 2023-03-31

### Added

- Extend `GiantSwarmAdmin` policy to allow EFS service.
- Extend all policies with `iam:TagRole` to fix missing tags.
- Extend `GiantSwarmAdmin` policy with permissions for policy view and last access service.
- Add `sqs:*` permission to admin role.
- Add `iam:*OpenIDConnectProvider` permissions to support IAM roles for service accounts.
- Add `s3:PutObjectAcl` for uploading public objects.
- Add `ec2:CreateNetworkInterface` permission for resolver rules operator.

### Changed

- Limit S3 permissions for `GiantSwarmAWSOperator`
- Added `sns:Publish` permission to network-topology-operator policy
- Update permissions for resolver rules operator.
- Extend IAM permissions for `GiantSwarmAdmin` to allow rotating secrets.

### Removed

- Remove unused service permissions in `GiantSwarmAWSOperator`.

### Fixed

- Updated README with correct directories

## [2.0.0] - 2020-09-04

### Added

- Extend aws-operator policy with permissions required on control-plane
  account.
- Extract `arn_prefix` variable in `aws-operator-role` module to support CN
  regions.
- Extract `operator_user_name` variable in `aws-operator-role` module.
- Add `LisUsers` and `GetPolicyVersion` in `admin-access` policy.

### Changed

- Set role name to fixed value `GiantSwarmAWSOperator` in `aws-operator-role`
  module.
- Update aws-operator policy with additional IAM `role/*-vpc-peer-access`
  resource to the in `aws-operator-role` module.
- Rename `tenant-aws-role` module to `aws-operator-role`.
- Rename `admin-role` module to `adming-role`.
- Rename `control-plane-aws-user` module to `aws-operator-user`.
- Rename variable `tenant_accout_id` to `target_account_id` in
  `aws-operator-role` module.

### Removed

- Remove `operator_role_name` variable from `aws-operator-role` module.

### Fixed

- Fix policy versioning by storing it locally inside the module.

## [1.0.0] - 2020-09-04

### Added

- First release.

[Unreleased]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.9.0...HEAD
[8.9.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.8.0...v8.9.0
[8.8.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.7.0...v8.8.0
[8.7.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.6.3...v8.7.0
[8.6.3]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.6.2...v8.6.3
[8.6.2]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.6.1...v8.6.2
[8.6.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.6.0...v8.6.1
[8.6.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.5.1...v8.6.0
[8.5.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.5.0...v8.5.1
[8.5.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.4.0...v8.5.0
[8.4.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.3.0...v8.4.0
[8.3.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.2.2...v8.3.0
[8.2.2]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.2.1...v8.2.2
[8.2.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.2.0...v8.2.1
[8.2.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.1.0...v8.2.0
[8.1.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v8.0.0...v8.1.0
[8.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.7.0...v8.0.0
[7.7.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.6.4...v7.7.0
[7.6.4]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.6.3...v7.6.4
[7.6.3]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.6.2...v7.6.3
[7.6.2]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.6.1...v7.6.2
[7.6.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.6.0...v7.6.1
[7.6.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.5.0...v7.6.0
[7.5.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.4.0...v7.5.0
[7.4.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.3.0...v7.4.0
[7.3.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.2.0...v7.3.0
[7.2.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.1.2...v7.2.0
[7.1.2]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.1.1...v7.1.2
[7.1.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.1.0...v7.1.1
[7.1.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.0.1...v7.1.0
[7.0.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v7.0.0...v7.0.1
[7.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v6.0.0...v7.0.0
[6.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.6.0...v6.0.0
[5.6.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.5.1...v5.6.0
[5.5.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.5.0...v5.5.1
[5.5.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.4.1...v5.5.0
[5.4.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.4.0...v5.4.1
[5.4.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.3.0...v5.4.0
[5.3.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.2.0...v5.3.0
[5.2.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.1.0...v5.2.0
[5.1.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v5.0.0...v5.1.0
[5.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v4.3.1...v5.0.0
[4.3.1]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v4.3.0...v4.3.1
[4.3.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v4.2.0...v4.3.0
[4.2.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v4.1.0...v4.2.0
[4.1.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.4.0...v4.0.0
[3.4.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.3.0...v3.4.0
[3.3.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.1.0...v3.0.0
[3.1.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/giantswarm/giantswarm-aws-account-prerequisites/releases/tag/v1.0.0
