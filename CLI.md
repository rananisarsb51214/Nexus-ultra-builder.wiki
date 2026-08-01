# CLI

The **Nexus Ultra Builder CLI** is the official command-line interface for creating, managing, building, testing, and deploying projects. It provides a fast and scriptable workflow for developers, automation pipelines, and CI/CD environments.

---

# Overview

The CLI simplifies project lifecycle management by exposing platform features through easy-to-use commands.

## Core Capabilities

- Create Projects
- Generate Code
- Generate APIs
- Generate Database Schemas
- Install Templates
- Manage Plugins
- Run Development Server
- Build Projects
- Execute Tests
- Deploy Applications

---

# Installation

## npm

```bash
npm install -g @nexus-ultra/builder-cli
```

## pnpm

```bash
pnpm add -g @nexus-ultra/builder-cli
```

## Yarn

```bash
yarn global add @nexus-ultra/builder-cli
```

---

# Verify Installation

```bash
nub --version
```

Example output:

```text
Nexus Ultra Builder CLI v1.0.0
```

---

# Command Structure

```text
nub <command> [options]
```

---

# Project Commands

Create a new project:

```bash
nub create
```

Create from a template:

```bash
nub create --template saas
```

Open an existing project:

```bash
nub open
```

List projects:

```bash
nub list
```

Delete a project:

```bash
nub delete <project-name>
```

---

# AI Commands

Generate code:

```bash
nub generate code
```

Generate a website:

```bash
nub generate website
```

Generate an application:

```bash
nub generate app
```

Generate an API:

```bash
nub generate api
```

Generate a database:

```bash
nub generate database
```

---

# Development Commands

Start development server:

```bash
nub dev
```

Build project:

```bash
nub build
```

Preview production build:

```bash
nub preview
```

Run production server:

```bash
nub start
```

---

# Testing Commands

Run all tests:

```bash
nub test
```

Run unit tests:

```bash
nub test:unit
```

Run integration tests:

```bash
nub test:integration
```

Run end-to-end tests:

```bash
nub test:e2e
```

---

# Deployment Commands

Deploy application:

```bash
nub deploy
```

Deploy to Vercel:

```bash
nub deploy vercel
```

Deploy with Docker:

```bash
nub deploy docker
```

---

# Plugin Commands

Install a plugin:

```bash
nub plugin install <plugin-name>
```

Update a plugin:

```bash
nub plugin update <plugin-name>
```

Remove a plugin:

```bash
nub plugin remove <plugin-name>
```

List installed plugins:

```bash
nub plugin list
```

---

# Template Commands

List templates:

```bash
nub template list
```

Install a template:

```bash
nub template install <template-name>
```

Update templates:

```bash
nub template update
```

---

# Configuration Commands

Initialize configuration:

```bash
nub init
```

Display current configuration:

```bash
nub config
```

Reset configuration:

```bash
nub config reset
```

---

# Help

Display all commands:

```bash
nub help
```

Get help for a specific command:

```bash
nub help generate
```

---

# Best Practices

- Keep the CLI updated to the latest release.
- Store API keys in environment variables.
- Use templates to accelerate development.
- Run automated tests before deployment.
- Integrate CLI commands into CI/CD pipelines.

---

# Future Roadmap

- Interactive Setup Wizard
- AI-Assisted Command Suggestions
- Remote Project Management
- Workspace Synchronization
- Multi-Project Commands
- Cloud Deployment Profiles
- Plugin Marketplace Integration

---

# Related Documentation

- [[SDK]]
- [[Configuration]]
- [[Environment Variables]]
- [[Deployment]]
- [[Workflow Automation]]
- [[Templates]]
- [[Architecture]]