# Contributing to n8n Templates

Thank you for your interest in contributing! This guide will help you get started.

## How to Contribute

### Submitting a New Template

1. **Fork this repository**

2. **Create your workflow in n8n**
   - Build and test your workflow thoroughly
   - Ensure it solves a real, common problem

3. **Export the workflow**
   - In n8n: Click on the workflow menu → Export → Download as File
   - Save as `workflow-name.json`

4. **Prepare the template**
   - Remove any personal credentials (they export as IDs, but double-check)
   - Use environment variables for sensitive data: `{{ $env.VARIABLE_NAME }}`
   - Add meaningful node names (not "Set", but "Transform Lead Data")

5. **Add documentation**
   - Create `docs/workflow-name.md` with:
     - Description of what the workflow does
     - Prerequisites (required credentials, external services)
     - Configuration steps
     - Customization options
     - Troubleshooting tips

6. **Update the README**
   - Add your template to the "Available Templates" table

7. **Submit a Pull Request**
   - Use a clear title: "Add: Workflow Name"
   - Describe what problem the workflow solves
   - Include a screenshot if helpful

### Template Requirements

Your template must:

- [ ] Solve a real, common business problem
- [ ] Work with n8n version 1.0+
- [ ] Use environment variables for credentials and configuration
- [ ] Have clear, descriptive node names
- [ ] Include error handling where appropriate
- [ ] Come with documentation

### Code Style

**Node Naming:**
```
Good: "Notion - Create Lead", "Telegram - Send Alert", "Transform Order Data"
Bad: "Set", "IF", "HTTP Request"
```

**Comments in Code nodes:**
```javascript
// Good
// Calculate total with VAT
const total = subtotal * (1 + vatRate / 100);

// Bad
const t = s * (1 + v / 100);
```

**Environment Variables:**
```javascript
// Good
{{ $env.TELEGRAM_CHAT_ID }}
{{ $env.NOTION_DATABASE_ID }}

// Bad (hardcoded values)
"123456789"
"abc123def456"
```

## Reporting Issues

Found a bug in a template? Please open an issue with:

1. **Template name** - Which workflow has the issue
2. **n8n version** - Your n8n version number
3. **Steps to reproduce** - What you did
4. **Expected behavior** - What should happen
5. **Actual behavior** - What actually happens
6. **Error messages** - Any error logs

## Suggesting Templates

Have an idea for a useful template? Open an issue with:

1. **Use case** - What problem would it solve?
2. **Services involved** - Which apps/APIs?
3. **Expected workflow** - Brief description of the flow

## Questions?

- Open a [Discussion](https://github.com/Bi-Gen/n8n-templates/discussions) for questions
- Check existing issues before creating new ones
- Join the [n8n Community](https://community.n8n.io) for general n8n help

## Code of Conduct

- Be respectful and constructive
- Help others learn
- Give credit where due
- Focus on the work, not the person

---

Thank you for making this project better!
