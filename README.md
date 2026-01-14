# n8n Workflow Templates

A curated collection of production-ready n8n workflow templates for business automation.

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=flat-square)](#contributing)

## Overview

This repository contains battle-tested n8n workflows that solve real business problems. Each template is documented, tested, and ready to import into your n8n instance.

**No fluff, no theory — just working automations.**

## Available Templates

| Template | Category | Description |
|----------|----------|-------------|
| [Lead Capture to Notion](workflows/lead-capture-notion.json) | CRM | Capture form submissions and organize leads in Notion |
| [Telegram Order Notifications](workflows/telegram-order-alerts.json) | E-commerce | Instant alerts when new orders come in |
| [Daily Database Backup](workflows/daily-db-backup.json) | DevOps | Automated PostgreSQL/MySQL backups to cloud storage |
| [Invoice Generator](workflows/invoice-generator.json) | Finance | Generate and send PDF invoices automatically |
| [Social Media Scheduler](workflows/social-scheduler.json) | Marketing | Schedule and post content across platforms |
| [Email to Task](workflows/email-to-task.json) | Productivity | Convert emails into actionable tasks |

## Quick Start

### 1. Download the template

```bash
# Clone the entire repository
git clone https://github.com/Bi-Gen/n8n-templates.git

# Or download a single workflow
curl -O https://raw.githubusercontent.com/Bi-Gen/n8n-templates/main/workflows/lead-capture-notion.json
```

### 2. Import into n8n

1. Open your n8n instance
2. Click **Add Workflow** → **Import from File**
3. Select the `.json` file
4. Configure your credentials (API keys, tokens, etc.)

### 3. Activate and test

Run a manual execution to verify everything works, then activate the workflow.

## Template Structure

Each workflow includes:

```
workflows/
├── template-name.json      # The workflow file
docs/
├── template-name.md        # Detailed documentation
    ├── Prerequisites
    ├── Configuration steps
    ├── Customization options
    └── Troubleshooting
```

## Requirements

- **n8n version**: 1.0+ (self-hosted or cloud)
- **Node.js**: 18+ (if self-hosted)
- **Credentials**: Vary by template (documented in each workflow's guide)

## Documentation

Detailed guides for each template are available in the [docs](docs/) folder:

- [How to Import Workflows](docs/importing-workflows.md)
- [Setting Up Credentials](docs/credentials-setup.md)
- [Customization Best Practices](docs/customization.md)

## Contributing

Contributions are welcome! If you have a workflow that solves a common problem:

1. Fork this repository
2. Add your workflow to `/workflows`
3. Add documentation to `/docs`
4. Submit a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Use Cases by Industry

<details>
<summary><strong>E-commerce</strong></summary>

- Order notifications to Telegram/Slack
- Inventory sync across platforms
- Abandoned cart recovery emails
- Review request automation

</details>

<details>
<summary><strong>Agencies & Freelancers</strong></summary>

- Lead capture and CRM integration
- Project kickoff automation
- Time tracking reports
- Invoice generation

</details>

<details>
<summary><strong>SaaS & Startups</strong></summary>

- User onboarding sequences
- Churn prevention alerts
- Usage analytics pipelines
- Support ticket routing

</details>

## Support

- **Issues**: Open a [GitHub Issue](https://github.com/Bi-Gen/n8n-templates/issues) for bugs or feature requests
- **Discussions**: Use [GitHub Discussions](https://github.com/Bi-Gen/n8n-templates/discussions) for questions

## About

Created and maintained by **[BI.Gen](https://bi-gen.it)** — Business automation for SMBs and professionals.

We help businesses work less and achieve more through intelligent automation.

- Website: [bi-gen.it](https://bi-gen.it)
- LinkedIn: [Lorenzo Sarnataro](https://linkedin.com/in/lorenzosarnataro)
- Instagram: [@bigen.it](https://instagram.com/bigen.it)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <i>Have a repetitive process that wastes your time? <a href="https://bi-gen.it">Let's automate it.</a></i>
</p>
