# Contributing to ECS Fargate Blue-Green CI/CD Pipeline

First off, thank you for considering contributing to this InfraTales project! This is an educational repository designed to demonstrate production-grade AWS infrastructure patterns using CDK with TypeScript.

## Code of Conduct

This project follows the InfraTales community standards:

- Be respectful and inclusive
- Welcome newcomers and help them learn
- Focus on constructive feedback
- Share knowledge openly
- Give credit where due

We will not tolerate harassment, discrimination, or unprofessional behavior.

## How Can I Contribute?

### Reporting Bugs

Found a bug? Please open an issue with:

- Clear title describing the problem
- Steps to reproduce
- Expected vs actual behavior
- Your environment (Node version, AWS CDK version, etc.)
- Relevant logs or error messages

### Suggesting Enhancements

Have an idea to improve this project? Open a GitHub Discussion with:

- Clear description of the enhancement
- Why it would be useful
- How it aligns with production-grade infrastructure
- Trade-offs and considerations

### Improving Documentation

Documentation improvements are always welcome:

- Fix typos or unclear explanations
- Add missing information
- Improve examples
- Update outdated content
- Add cost optimization tips

### Contributing Examples

Share your implementation:

- Real-world deployment scenarios
- Cost optimization strategies
- Security hardening examples
- Monitoring and alerting configurations

## Development Setup

### Prerequisites

- Node.js ≥ 18.0.0
- npm ≥ 9.0.0
- AWS CDK ≥ 2.100.0
- AWS CLI configured
- An AWS account (use a sandbox/dev account, not production)

### Getting Started

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ecs-fargate-blue-green-cicd.git
   cd ecs-fargate-blue-green-cicd
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Run tests:
   ```bash
   npm test
   ```

5. Create a branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Code Standards

### TypeScript Code

- Use TypeScript strict mode
- Follow existing code style
- Add JSDoc comments for complex logic
- Use descriptive variable names
- Prefer readability over cleverness

### Infrastructure Code

- Use descriptive resource names with environmentSuffix
- Add tags for cost allocation
- Follow AWS security best practices
- Add comments explaining WHY, not WHAT
- Consider cost implications

### Example Comment Style

```typescript
// GOOD: Explains reasoning
// Using Fargate Spot for non-critical tasks saves 70% on compute costs
// but may cause occasional task interruptions

// BAD: States the obvious
// Create ECS cluster
```

### Testing

- Write unit tests for stack constructs
- Add integration tests for critical paths
- Test with different environmentSuffix values
- Verify resource cleanup (RemovalPolicy.DESTROY)

## Commit Message Format

We use conventional commits:

```
<type>: <description>

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `perf`: Performance improvements
- `test`: Test additions or fixes
- `chore`: Maintenance tasks

Examples:
```
feat: add CloudWatch dashboard for pipeline metrics

fix: correct IAM permissions for CodeDeploy role

docs: add cost breakdown for multi-region deployment
```

## Pull Request Process

1. **Update Documentation**: If you changed functionality, update relevant docs
2. **Add Tests**: Ensure new code has test coverage
3. **Run Tests**: Make sure all tests pass
4. **Update README**: If applicable, update usage examples
5. **Check Attribution**: Ensure InfraTales attribution is intact

### PR Checklist

- [ ] Code follows existing style
- [ ] Tests added and passing
- [ ] Documentation updated
- [ ] No breaking changes (or clearly documented)
- [ ] InfraTales attribution preserved
- [ ] Commit messages follow conventional commits

### Review Process

- At least one maintainer approval required
- CI/CD checks must pass
- All discussions must be resolved
- Maintainers may request changes

## Attribution Requirements

This is an InfraTales project. All contributions must:

1. Maintain attribution to Rahul Ladumor / InfraTales
2. Not remove or alter copyright notices
3. Keep LICENSE and NOTICE files intact
4. Include "Originally created by Rahul Ladumor / InfraTales" in derivatives

See LICENSE for full attribution requirements.

## Recognition

Contributors will be recognized in:
- README contributors section
- Release notes for significant contributions
- Project documentation

## Questions?

- Open a GitHub Discussion for general questions
- Check existing issues and documentation
- Join our community discussions

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (InfraTales Open Source License).

---

## Getting Help

### For Beginners

New to Infrastructure as Code? Start here:

- Read the [Getting Started Guide](docs/GETTING_STARTED.md)
- Review the [Architecture Documentation](docs/ARCHITECTURE.md)
- Look for issues labeled `good first issue` or `help wanted`
- Ask questions in GitHub Discussions

### For Experienced Contributors

- Review [ARCHITECTURE.md](docs/ARCHITECTURE.md) for design decisions
- Check [COMPONENTS.md](docs/COMPONENTS.md) for technical details
- See [runbook.md](docs/runbook.md) for operational aspects

---

Thank you for contributing to InfraTales! Your efforts help others learn production-grade AWS infrastructure patterns.

**Remember**: Good infrastructure code teaches as much as it deploys.

— InfraTales Community
