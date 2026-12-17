# Awesome Mate [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources for [Symfony Mate](https://github.com/symfony/ai-mate) — the CLI that gives AI coding agents eyes into your PHP application.

## What is Symfony Mate?

**Symfony Mate** is a command-line tool that gives AI assistants deep knowledge about your PHP applications. It enables AI to understand your Symfony projects, analyze code, and provide contextual assistance.

Since `0.13`, Mate is a native CLI rather than an MCP server: agents call `vendor/bin/mate tools:call ...` directly, so any coding agent that can run a shell command can use it.

**MatesOfMate** is the community hub for building and sharing extensions that add framework-specific, CMS-specific, or domain-specific capabilities to Symfony Mate.

### What Can It Do?

- 🔍 **Code Understanding** - AI analyzes your application structure, entities, services, and configurations
- 🔌 **Extensible** - Community extensions add support for frameworks, CMSs, and libraries
- 🤖 **AI-Powered** - Works with Claude Code, Codex, Cursor, JetBrains AI Assistant, and any agent that can run a command

---

## Quick Start

```bash
# Install Symfony Mate
composer require --dev symfony/ai-mate

# Initialize project-local Mate files
vendor/bin/mate init

# Install official extensions
composer require --dev symfony/ai-symfony-mate-extension
composer require --dev symfony/ai-monolog-mate-extension

# Install community extensions (optional)
composer require --dev matesofmate/phpunit-extension

# Refresh discovery artifacts if needed
vendor/bin/mate discover

# See what the agent can call
vendor/bin/mate tools:list
vendor/bin/mate tools:call phpunit-run --mode=summary
```

Extension discovery is handled automatically after Composer install and update. `mate init` and `mate discover` write the agent instructions (`AGENTS.md`, `mate/AGENT_INSTRUCTIONS.md`) that tell your coding agent which tools exist and when to use them.

---

## Contents

- [Official Resources](#official-resources)
- [Extensions](#extensions)
  - [CMS](#cms)
  - [E-commerce](#e-commerce)
  - [Frameworks](#frameworks)
  - [Libraries](#libraries)
- [Development Tools](#development-tools)
  - [Testing](#testing)
  - [Static Analysis](#static-analysis)
  - [Dependency Management](#dependency-management)
- [Extension Development](#extension-development)
- [Tools & Integrations](#tools--integrations)
  - [AI Coding Agents](#ai-coding-agents)
  - [Related AI Tools](#related-ai-tools)
- [Articles & Tutorials](#articles--tutorials)
- [Videos](#videos)
- [Community](#community)
- [Contributing](#contributing)

---

## Official Resources

- [Symfony AI](https://ai.symfony.com/) - Official landing page for the Symfony AI initiative
- [symfony/ai-mate](https://github.com/symfony/ai-mate) - Official Mate CLI implementation
- [Symfony AI Documentation](https://symfony.com/doc/current/ai/index.html) - Complete guide to Symfony AI components
- [Mate Component Guide](https://symfony.com/doc/current/ai/components/mate.html) - Detailed Mate documentation
- [Integration Guide](https://symfony.com/doc/current/ai/components/mate/integration.html) - Setup with Claude, JetBrains, and other AI coding agents
- [Creating Extensions](https://symfony.com/doc/current/ai/components/mate/creating-extensions.html) - Build your own Mate extensions
- [symfony/ai](https://github.com/symfony/ai) - Symfony AI components for embeddings, LLM integrations, and more
- [symfony/ai-demo](https://github.com/symfony/ai-demo) - Demo application showcasing Symfony AI capabilities
- [Symfony AI Spotlight: Mate, an Agent's Way into Your Runtime](https://symfony.com/blog/symfony-ai-spotlight-mate-an-agent-s-way-into-your-runtime) - Official Symfony blog walkthrough of what Mate exposes, how agents discover it, and how to extend it

---

## Extensions

Community-built Symfony Mate extensions that add framework-specific, CMS-specific, or domain-specific tools and resources.

### CMS

- [konradmichalik/typo3-ai-mate](https://github.com/konradmichalik/typo3-ai-mate) - TYPO3 extension exposing TCA, pages, TypoScript, middlewares, logs, and request profiles
- [open-dxp/mate-extension](https://github.com/open-dxp/mate-extension) - OpenDXP installation facts and skills for coding agents
- [softspring/cms-mate-extension](https://github.com/softspring/cms-mate-extension) - Read-only content tools for the Armonic CMS
- [sulu/sulu-mate-extension](https://github.com/sulu/sulu-mate-extension) - Sulu CMS tools for AI-assisted content management workflows

<!-- Want to add your CMS extension? Examples we'd love to see:
- WordPress integration
- Drupal extension
-->

### E-commerce

- [dylvn/oro-mate-extension](https://github.com/Dylvn-oro/oro-mate-extension) - OroCommerce introspection tools
- [sylius/sylius-mate-extension](https://github.com/Sylius/sylius-mate-extension) - Sylius runtime domain for coding agents: resources, hooks, grids, routes, services, plus skills
- [sylius/sylius-ai-dev-tools](https://github.com/Sylius/sylius-ai-dev-tools) - Pack for Sylius Standard projects bundling the Sylius extension with the Symfony, Monolog, PHPUnit, and PHPStan extensions

<!-- Want to add your e-commerce extension? Examples we'd love to see:
- Shopware
- Magento
-->

### Frameworks

- [symfony/ai-symfony-mate-extension](https://packagist.org/packages/symfony/ai-symfony-mate-extension) - Official Symfony framework integration tools and resources

<!-- Want to add your framework extension? Examples we'd love to see:
- API Platform - REST/GraphQL API discovery and schema tools
- EasyAdmin - Admin panel introspection and configuration
- Laravel - Cross-framework PHP support
-->

### Libraries

- [ineersa/database-extension](https://packagist.org/packages/ineersa/database-extension) - Database extension for Symfony Mate with tools and resources for database workflows
- [locastic/api-platform-translation-bundle](https://github.com/Locastic/ApiPlatformTranslationBundle) - Skills for API Platform entity translations: translatable resources, filters, writes, DTOs
- [locastic/loggastic](https://github.com/Locastic/Loggastic) - Skill for Doctrine entity activity logs and audit trails: loggable entities, storage, reading logs
- [symfony/ai-monolog-mate-extension](https://packagist.org/packages/symfony/ai-monolog-mate-extension) - Official Monolog logging integration for log analysis and debugging

<!-- Want to add your library extension? Examples we'd love to see:
- Doctrine - Advanced entity schema, migration, and query tools
- Messenger - Queue, handler, and transport introspection
- Workflow - State machine and workflow analysis
- Validator - Validation constraint discovery
-->

---

## Development Tools

Extensions for testing, static analysis, and code quality tools.

### Testing

- [matesofmate/phpunit-extension](https://packagist.org/packages/matesofmate/phpunit-extension) - PHPUnit testing tools with test discovery and token-optimized output

<!-- Want to add your testing tool extension? Examples we'd love to see:
- Behat - BDD testing and scenario tools
- Codeception - Acceptance, functional, and unit testing
- PHPSpec - Specification-based testing
-->

### Static Analysis

- [matesofmate/phpstan-extension](https://packagist.org/packages/matesofmate/phpstan-extension) - PHPStan static analysis with error reporting and token-optimized output
- [matesofmate/rector-extension](https://packagist.org/packages/matesofmate/rector-extension) - Rector refactoring workflows with safe dry-run previews and explicit apply

<!-- Want to add your static analysis extension? Examples we'd love to see:
- Psalm - Alternative static analysis tool
- PHP CS Fixer - Code style analysis and fixing
- PHP_CodeSniffer - Code standards checking
-->

### Dependency Management

- [matesofmate/composer-extension](https://packagist.org/packages/matesofmate/composer-extension) - Composer dependency tools with package explanation workflows and token-optimized output

<!-- Want to add your dependency management extension? Examples we'd love to see:
- Private Packagist - Private package repository integration
- Security Checker - Dependency vulnerability scanning
-->

---

## Extension Development

Want to build your own Symfony Mate extension?

### Getting Started

1. **Use the Template** - Start from [extension-template](https://github.com/matesofmate/extension-template)
2. **Read the Guide** - Follow the [Creating Extensions](https://symfony.com/doc/current/ai/components/mate/creating-extensions.html) documentation
3. **Submit Your Extension** - Share it with the community via [issue submission](https://github.com/matesofmate/.github/issues)

### Resources

- [Extension Template](https://github.com/matesofmate/extension-template) - Starter template with examples
- [Contributing Guidelines](https://github.com/matesofmate/.github/blob/main/CONTRIBUTING.md) - Standards and best practices
- [MatesOfMate Organization](https://github.com/matesofmate) - Browse existing extensions

---

## Tools & Integrations

### AI Coding Agents

Agents that can run `vendor/bin/mate` in your project:

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Command-line interface for autonomous AI-powered development
- [Codex](https://developers.openai.com/codex) - OpenAI's coding agent for the terminal and IDE
- [Cursor](https://cursor.com/) - AI-first editor with an agent that runs project commands
- [JetBrains AI Assistant](https://www.jetbrains.com/ai/) - IDE-integrated AI for PhpStorm, IntelliJ, and more

### Related AI Tools

- [Agent Skills](https://code.claude.com/docs/en/skills) - The skill format Mate installs into `.agents/skills` and `.claude/skills`
- [AGENTS.md](https://agents.md/) - The agent instruction convention Mate writes into your project

---

## Articles & Tutorials

- [AI-Shortnews: Symfony UX Skills und AI Mate v0.6.0](https://d-schwenker.de/blog/ai-shortnews-symfony-ux-skills-und-ai-mate-v0-6-0) - Overview of Symfony UX Skills and AI Mate v0.6.0, with practical adoption guidance for teams using AI coding agents
- [Symfony AI Mate with DDEV](https://blog.bitexpert.de/blog/symfony_ai_mate_ddev) - How to integrate Symfony AI Mate with DDEV, including setup and AI coding agent configuration
- [Symfony AI Mate: MCP Server für PHP 2026](https://nevercodealone.de/de/glossare/ki-tools-2026/symfony-ai-mate) - Comprehensive glossary entry covering setup, extensions, Vibe Coding workflows, and DSGVO-compliant usage
- [SymfonyLive Berlin 2026: Was die AI-Talks für Ihre Projekte bedeuten](https://d-schwenker.de/blog/symfonylive-berlin-2026-was-die-ai-talks-fur-ihre-projekte-bedeuten) - Conference recap analyzing AI talks including Symfony AI, MCP, and AI Mate with adoption guidance
- [Giving AI Assistants Eyes: Reflecting on My Symfony Mate Talk at SymfonyLive Berlin](https://sulu.io/blog/giving-ai-assistants-eyes-reflecting-on-my-symfony-mate-talk-at-symfonylive-berlin) - Post-conference reflection on the SymfonyLive Berlin 2026 Symfony Mate talk with key takeaways
- [Symfony Mate: Give Your AI Assistant Eyes Into Your Application](https://github.com/wachterjohannes/symfony-mate-berlin) - SymfonyLive Berlin 2026 talk with slides and an N+1 profiler demo
- [Giving AI Assistants Eyes: Highlights from the Symfony Mate Talk](https://www.linkedin.com/pulse/giving-ai-assistants-eyes-highlights-from-symfony-mate-wachter-yfuwe/) - LinkedIn article recapping the SymfonyLive Berlin Symfony Mate talk and key takeaways
- [The Mate Journey: how an idea became a tool](https://johanneswachter.dev/blog/mate-journey/) - The origin story of Symfony Mate, from a moment of quiet rivalry at a conference to a prototype built on a train with no internet connection
- [Giving AI assistants eyes](https://johanneswachter.dev/blog/giving-ai-assistants-eyes/) - Highlights from the Symfony Mate Q&A on letting AI assistants look inside your running app, and why better context beats more context
- [Kill the MCP](https://johanneswachter.dev/blog/kill-the-mcp/) - The argument for dropping Mate's MCP server in favor of a CLI plus Agent Skills
- [Skills over MCP: shipping Symfony know-how with Mate](https://johanneswachter.dev/blog/skills-over-mcp/) - How Mate ships Symfony-specific judgment as Agent Skills, not just tools
- [The last mile: distributing Agent Skills to real agents](https://johanneswachter.dev/blog/the-last-mile/) - What it actually takes to get a shipped skill discovered and used by a coding agent
- [The hardest code to delete is your own](https://johanneswachter.dev/blog/the-hardest-code-to-delete/) - Reflecting on removing the MCP architecture he had built and championed for Mate
- [The Mate Lab: does an agent actually use a dev tool?](https://johanneswachter.dev/blog/mate-lab/) - Measures whether Mate's CLI-plus-skills discovery layer actually gets used by an agent, the benchmark behind dropping Mate's MCP server
- [killerwolf/mcp-profiler-bundle](https://github.com/killerwolf/mcp-profiler-bundle) - Hamdi Laadhari's MCP bundle for Symfony profiler access, built independently in March 2025 and deprecated in favor of Mate ([h4md1.fr](https://h4md1.fr))

*Know a great article? [Submit a PR](https://github.com/matesofmate/awesome-mate/pulls)!*

<!-- Example format:
- [Getting Started with Symfony Mate](https://example.com) - Beginner's guide to AI-assisted PHP development
- [Building Mate Extensions](https://example.com) - Tutorial on creating custom Symfony Mate extensions
- [AI-Powered Symfony Development](https://example.com) - Advanced workflows and best practices
-->

---

## Videos

- [Un agent IA qui connaît VRAIMENT votre projet Symfony](https://www.youtube.com/watch?v=pI2rxNkqImw) - French walkthrough demonstrating Symfony Mate with Claude Code, Cursor, and JetBrains AI

*Know a great video? [Submit a PR](https://github.com/matesofmate/awesome-mate/pulls)!*

<!-- Example format:
- [SymfonyCon 2025: AI-Powered Development](https://youtube.com/...) - Conference talk introducing Symfony AI
- [Building with Symfony Mate](https://youtube.com/...) - Screencast demonstrating agent integration
- [Creating Mate Extensions](https://youtube.com/...) - Tutorial on extension development
-->

---

## Community

Connect with the Symfony Mate and MatesOfMate community:

- 🐙 [MatesOfMate GitHub](https://github.com/matesofmate) - Browse extensions and contribute
- 💼 [Symfony Slack #ai-initiative](https://symfony.com/slack) - Chat with the Symfony AI community

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) for details on:

- 📝 Adding resources to this list
- 🔍 Quality standards for submissions
- ✅ Review process and requirements

**TL;DR**: Search for duplicates, use the format `[Name](url) - Description`, keep descriptions objective and concise, submit a PR.

---

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This work is licensed under the MIT License.

---

*"Because every Mate needs Mates"* 🤝
