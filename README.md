# Agentic Web Researcher 🕵️‍♂️🕸️

A multi-agent AI system that coordinates web research, content scraping, and summarization to produce comprehensive insights and reports.

## Overview

This project implements a multi-agent architecture where a primary coordinator agent delegates tasks to specialized sub-agents to automate web research:
- **Web Research Coordinator** (`root_agent.yaml`): The master agent that orchestrates the overall workflow and instructions.
- **Research Agent** (`research_agent.yaml`): Handles web searching and scraping using the Firecrawl MCP tool, and analyzes web content for patterns and raw insights.
- **Summary Agent** (`summary_agent.yaml`): Synthesizes the raw findings into structured, comprehensive, and actionable reports.

Built with the [Google ADK](https://github.com/google/adk-python) and powered by Google's Gemini models (specifically `gemini-2.5-flash-lite`), this system takes high-level research topics or URLs and automatically performs deep extraction and synthesis.

## Features
- **Multi-Agent Coordination**: Seamless task delegation between the orchestrator, researcher, and summarizer.
- **Firecrawl Integration**: Automated, high-quality web scraping and content extraction.
- **Config-Driven Design**: Easy-to-modify YAML configurations defining each agent's behavior and system prompts.

## Getting Started

### Prerequisites

Ensure you have your environment variables set up in a `.env` file:
- `GEMINI_API_KEY`: Your Google Gemini API key
- *Firecrawl dependencies/API keys if appropriately configured.*

### Running the Agents

*Instructions for running the Google ADK project and invoking the `web_research_coordinator` agent go here.*
