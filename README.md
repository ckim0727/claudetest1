# claudetest1

A test repository for exploring GitHub integration with Claude Code, an AI-powered coding assistant.

## About

This repository demonstrates the integration between GitHub and Claude Code through GitHub Actions. Claude Code can be triggered by mentioning `@claude` in issues, pull requests, and comments to help with various development tasks.

## Features

- **Automated AI Assistance**: Trigger Claude Code by mentioning `@claude` in GitHub issues or pull requests
- **GitHub Actions Integration**: Seamless workflow automation using the Claude Code action
- **Interactive Development**: Get help with code reviews, implementation, and questions directly in GitHub

## Setup Instructions

### Prerequisites

- A GitHub account with access to this repository
- An Anthropic API key (required for Claude Code functionality)

### Configuration

1. **Clone the repository**:
   ```bash
   git clone https://github.com/ckim0727/claudetest1.git
   cd claudetest1
   ```

2. **Configure API Key**:
   - Go to your repository settings
   - Navigate to **Secrets and variables** > **Actions**
   - Add a new repository secret named `ANTHROPIC_API_KEY` with your Anthropic API key

3. **Workflow Setup**:
   The Claude Code workflow is already configured in `.github/workflows/claude.yml` and will automatically run when:
   - Issues are opened or assigned with `@claude` mentioned
   - Comments are created with `@claude` mentioned
   - Pull request reviews contain `@claude`

## Usage

To use Claude Code in this repository:

1. **Create an issue** or **comment on an existing issue/PR**
2. **Mention `@claude`** followed by your request
3. Claude will respond in the same thread with analysis, code changes, or answers

Example:
```
@claude Please review the authentication logic in src/auth.js
```

## Learn More

- [Claude Code Documentation](https://github.com/anthropics/claude-code-action)
- [Claude Code Action on GitHub Marketplace](https://github.com/marketplace/actions/claude-code)
- [Anthropic Documentation](https://docs.anthropic.com)

## License

This is a test repository for demonstration purposes.
