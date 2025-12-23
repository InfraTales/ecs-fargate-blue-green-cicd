# Security Policy

## Supported Versions

We release patches for security vulnerabilities for the following versions:

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | ✓ |
| < 1.0   | ✗                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **rahul.ladumor@infratales.com**

You should receive a response within 48 hours. If for some reason you do not, please follow up via email to ensure we received your original message.

### What to Include

Please include the following information (as much as you can provide):

- Type of issue (e.g. privilege escalation, credential exposure, etc.)
- Full paths of source file(s) related to the issue
- The location of the affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue, including how an attacker might exploit it

This information will help us triage your report more quickly.

## Security Best Practices

When deploying this infrastructure:

### AWS Credentials

- **Never commit AWS credentials** to the repository
- Use IAM roles with least-privilege permissions
- Enable MFA for AWS console access
- Rotate access keys regularly (max 90 days)
- Use AWS Secrets Manager or SSM Parameter Store for sensitive data
- Enable CloudTrail for audit logging

### Infrastructure Security

#### Network Security
- **VPC**: ECS tasks run in private subnets with NAT Gateway for outbound access
- **Security Groups**: Restrictive ingress rules, only necessary ports open
- **ALB**: Internet-facing but with WAF integration recommended
- **TLS**: Use HTTPS for ALB listeners (this example uses HTTP for simplicity)

#### Encryption
- **At Rest**:
  - ECR images scanned on push
  - S3 buckets with SSE-S3 encryption
  - CloudWatch Logs encrypted
- **In Transit**:
  - TLS 1.2+ for all service communication
  - HTTPS recommended for ALB listeners

#### IAM Security
- **Least Privilege**: All roles follow principle of least privilege
- **Task Role**: Minimal permissions for ECS tasks
- **Execution Role**: Only necessary ECR and CloudWatch permissions
- **CodeBuild**: Scoped to specific resources and actions
- **No Wildcards**: Avoid `*` in resource ARNs where possible

### Code Security

- Run `npm audit` regularly to check for vulnerabilities
- Keep CDK and dependencies up to date
- Review third-party packages before use
- Use TypeScript strict mode for type safety
- Enable dependabot for automated dependency updates

### Deployment Security

#### Environment Separation
- **Development**: Use separate AWS accounts from production
- **Testing**: Never use production data in test environments
- **Staging**: Mirror production but with isolated credentials
- **Production**: Locked down with strict change control

#### Secrets Management
- **SSM Parameters**: Used for Slack webhook and endpoints
- **Never Hardcode**: Secrets in code or CloudFormation outputs
- **Encryption**: Use SecureString type for SSM parameters
- **Access Control**: Restrict IAM access to specific parameter paths

#### CI/CD Pipeline Security
- **Source Control**: CodeCommit with branch protection or S3 with versioning
- **Artifact Security**: Encrypted S3 bucket with lifecycle policies
- **Manual Approval**: Required before production deployment
- **Rollback**: Auto-rollback on deployment failures or alarms

### Security Checklist

Before deploying to production:

- [ ] Enable CloudTrail for audit logging
- [ ] Configure AWS Config for compliance monitoring
- [ ] Set up AWS GuardDuty for threat detection
- [ ] Enable VPC Flow Logs for network monitoring
- [ ] Configure Security Hub for security standards (CIS, PCI-DSS)
- [ ] Review all IAM policies for least privilege
- [ ] Enable encryption for all data stores
- [ ] Use HTTPS/TLS for ALB listeners
- [ ] Configure WAF rules for ALB
- [ ] Set up monitoring and alerting (CloudWatch)
- [ ] Enable container insights for ECS
- [ ] Configure backup and disaster recovery
- [ ] Document security procedures and runbooks
- [ ] Train team on security best practices
- [ ] Conduct security review or penetration test
- [ ] Enable ECR image scanning
- [ ] Set up SNS notifications for security events

### Known Security Considerations

#### ECS Fargate
- **Public IP Assignment**: Tasks have public IPs (use NAT Gateway instead in production)
- **Security Group**: Ensure only ALB can reach ECS tasks
- **Task Definition**: Review container security settings
- **Secrets**: Use ECS secrets for sensitive environment variables

#### Application Load Balancer
- **HTTP vs HTTPS**: Example uses HTTP for simplicity (use HTTPS in production)
- **Security Headers**: Add security headers via Lambda@Edge or custom response
- **DDoS**: Use AWS Shield Standard (enabled by default) or Shield Advanced
- **Rate Limiting**: Configure WAF rate-based rules

#### CodePipeline
- **Source Security**: S3 source bucket is encrypted and private
- **Artifact Encryption**: All artifacts encrypted in transit and at rest
- **Approval Notifications**: SNS topic for manual approvals
- **Least Privilege**: Pipeline role has minimal required permissions

#### CodeBuild
- **Privileged Mode**: Required for Docker builds (use with caution)
- **Environment Variables**: Avoid storing secrets, use SSM Parameter Store
- **VPC Access**: Not in VPC (add VPC config if accessing private resources)
- **Image Security**: Uses AWS managed build images (regularly patched)

#### CodeDeploy
- **Blue/Green**: Minimizes downtime and enables easy rollback
- **Alarms**: Auto-rollback on CloudWatch alarm breaches
- **Test Listener**: Allows validation before production traffic shift
- **Termination Wait**: 5 minute wait before terminating old tasks

#### Lambda Function (Slack Notifier)
- **Runtime**: Node.js 18.x (keep updated)
- **Permissions**: Only SSM GetParameter for webhook URL
- **Timeout**: 30 seconds (appropriate for HTTP calls)
- **Error Handling**: Logs errors to CloudWatch

### Compliance Considerations

This infrastructure helps meet various compliance requirements:

- **SOC 2**: Audit logging via CloudTrail, encryption at rest and in transit
- **PCI-DSS**: Network isolation, encryption, access controls
- **HIPAA**: Encryption, audit logging, access controls (requires BAA with AWS)
- **GDPR**: Data encryption, audit trails, data lifecycle management

### Incident Response

If you discover a security incident:

1. **Contain**: Isolate affected resources immediately
2. **Assess**: Determine scope and impact
3. **Eradicate**: Remove threat and patch vulnerabilities
4. **Recover**: Restore normal operations
5. **Document**: Log incident details for post-mortem
6. **Learn**: Update procedures to prevent recurrence

### Monitoring and Alerting

Enable these CloudWatch alarms:

- Unauthorized API calls (CloudTrail)
- Root account usage
- IAM policy changes
- Security group changes
- Network ACL changes
- S3 bucket policy changes
- Failed console login attempts
- ECS task failures
- ALB 5xx errors
- CodePipeline failures

### Regular Security Tasks

- **Weekly**: Review CloudWatch alarms and logs
- **Monthly**: Run security assessment and vulnerability scans
- **Quarterly**: Review IAM permissions and access keys
- **Annually**: Conduct security audit and penetration test

## Responsible Disclosure

We follow the principle of responsible disclosure:

1. **Report Received**: Acknowledged within 48 hours
2. **Investigation**: Issue investigated and confirmed
3. **Patch Development**: Fix developed and tested
4. **Security Advisory**: Drafted and reviewed
5. **Patch Release**: Released with security advisory
6. **Public Disclosure**: After users have time to update (typically 90 days)

We appreciate your efforts to responsibly disclose your findings and will make every effort to acknowledge your contributions.

## Security Updates

Security updates will be released as soon as possible after a vulnerability is confirmed. Updates will be announced via:

- GitHub Security Advisories
- Repository releases page
- README security section
- Security mailing list (if subscribed)

## Questions?

If you have questions about this security policy:

- Open a GitHub Discussion
- Contact the maintainers at rahul.ladumor@infratales.com
- Review AWS security best practices documentation

## Resources

- [AWS Security Best Practices](https://aws.amazon.com/security/best-practices/)
- [AWS Well-Architected Framework - Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)

---

**Remember**: Security is not a one-time task but an ongoing process. Stay vigilant, keep learning, and always follow the principle of least privilege.

— InfraTales Security Team
