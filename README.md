# Orkflow

A workflow orchestration engine with LLM integration and MCP support.

## Features

- **Multi-LLM Support**: Integrate with OpenAI, Gemini, Ollama, and more
- **MCP Integration**: Connect to Model Context Protocol servers
- **Workflow Execution**: Define and execute complex workflows with branching logic
- **Session Management**: Track and search workflow execution sessions
- **Built-in Tools**: Calculator, file operations, script execution
- **Vector Search**: Search workflows using semantic similarity

## Installation

```bash
go install github.com/shri771/Orkflow/cmd/orka@latest
```

## Quick Start

```bash
orka run workflow.yaml
```

## Configuration

Create a `config.yaml` file to configure your agents and models:

```yaml
agents:
  - id: agent1
    model: gpt-4
    role: "Assistant"
    goal: "Help users"
    tools:
      - calculator
      - file_reader

models:
  - name: gpt-4
    provider: openai
    apiKey: ${OPENAI_API_KEY}
```

## Documentation

For more information, visit the [documentation](./docs).

## License

MIT
