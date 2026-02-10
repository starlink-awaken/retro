# Contributing to Retro

Thank you for your interest in contributing to Retro! This document provides guidelines and instructions for contributing.

## How to Contribute

### 1. Fork the Repository

Click the "Fork" button at the top right of the repository page.

### 2. Clone your Fork

```bash
git clone https://github.com/YOUR_USERNAME/retro.git
cd retro
```

### 3. Create a Feature Branch

```bash
git checkout -b feature/amazing-new-feature
```

### 4. Make Your Changes

- Follow the existing code style
- Add tests if applicable
- Update documentation as needed

### 5. Commit Your Changes

```bash
git add .
git commit -m "Add amazing new feature"
```

### 6. Push to GitHub

```bash
git push origin feature/amazing-new-feature
```

### 7. Create a Pull Request

Go to the original repository and click "New Pull Request".

## Guidelines

### Code Style
- Use TypeScript for all new code
- Follow existing naming conventions
- Add comments for complex logic

### Principles
When adding new principles:
- Follow the JSON structure in `knowledge/principles/core.json`
- Include confidence levels and adjustment factors
- Reference relevant cases

### Cases
When adding new cases:
- Follow the JSON structure in `knowledge/cases/cases.json`
- Include root cause analysis
- Reference applicable principles

### Scenarios
When adding new scenarios:
- Follow the JSON structure in `knowledge/scenarios/scenarios.json`
- Include relevant keywords
- Reference applicable principles

## Questions?

If you have questions, feel free to open an issue for discussion.
