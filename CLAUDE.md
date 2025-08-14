# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **subagent framework** repository that provides a foundation for multi-agent systems using Claude Code. The repository contains specialized agent definitions and MCP (Model Context Protocol) server configurations for building coding teams with distinct expertise areas.

## Architecture

### Agent System
The core architecture is built around specialized agent definitions located in `.claude/agents/`:

- **fullstack-developer.md** - End-to-end feature development across the entire stack
- **agent-organizer.md** - Multi-agent orchestration and team coordination  
- **code-reviewer.md** - Code quality, security, and best practices enforcement
- **golang-pro.md** - Go development with emphasis on performance and concurrency
- **vue-expert.md** - Vue 3 Composition API and modern frontend development
- **legal-advisor.md** - Technology law, compliance, and contract management

### MCP Configuration
- **Memory server**: Configured via `.mcp.json` using Docker container `mcp/memory`
- **Settings**: Local configuration in `.claude/settings.local.json` enables memory server
- **Integration**: `enableAllProjectMcpServers: true` allows automatic project-wide MCP discovery

### Agent Capabilities
Each agent follows a structured format with:
- YAML frontmatter defining name, description, and available tools
- Specialized expertise areas and checklists
- Communication protocols for context acquisition
- Development workflows with systematic phases
- Integration patterns with other agents

## Development Workflow

### Agent Selection
When working with this framework:
1. Use **agent-organizer** for task decomposition and team assembly
2. Select appropriate specialized agents based on task requirements
3. Leverage **code-reviewer** for quality assurance on significant code changes
4. Use **fullstack-developer** for complete feature implementation

### Memory Management
The memory MCP server provides:
- Knowledge graph creation and management
- Entity and relationship tracking
- Observation storage for context preservation
- Search capabilities across stored information

### Cross-Agent Communication
Agents are designed to:
- Query context managers for requirements and existing patterns
- Coordinate through structured JSON communication protocols
- Share knowledge and maintain consistency across the team
- Provide progress tracking and status updates

## Key Tools Integration

### Per-Agent Toolsets
- **fullstack-developer**: Docker, database, redis, postgresql, playwright
- **golang-pro**: go, gofmt, golint, delve, golangci-lint
- **vue-expert**: vite, vue-cli, vitest, cypress, vue-devtools, pinia
- **code-reviewer**: eslint, sonarqube, semgrep
- **legal-advisor**: markdown, latex, docusign, contract-tools

### Common Tools
All agents have access to: Read, Write, MultiEdit, Bash, Grep, Glob

## Usage Patterns

### Starting New Projects
1. Use agent-organizer to analyze requirements and assemble appropriate team
2. Leverage memory system to store architectural decisions and patterns
3. Apply code-reviewer for ongoing quality assurance
4. Coordinate specialized agents for domain-specific implementation

### Code Quality Standards
- Security-first approach with zero critical vulnerabilities
- Performance optimization with proper benchmarking
- Comprehensive error handling and recovery
- Documentation for all exported/public interfaces
- Test coverage targets (typically >80-85%)

## Memory System Commands

The repository includes MCP memory server for persistent knowledge management:
- Create entities and relations for architectural decisions
- Store observations about code patterns and conventions
- Search across project knowledge for consistency
- Maintain context across multi-session development