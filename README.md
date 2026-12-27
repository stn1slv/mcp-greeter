# mcp-greeter

A small example MCP (Model Context Protocol) server in Go. It has one tool, `greet`, and one prompt, and uses the official Go SDK, `github.com/modelcontextprotocol/go-sdk`.

## What it does

- The `greet` tool accepts `{ "name": "..." }` and returns the greeting `Ćao <name>`.
- The `greeting_prompt` prompt tells the model how to call the `greet` tool. It has one required argument, `name`.

## Requirements

- Go 1.25.1 or later

## Build

From the repository root:

```bash
go build -o mcp-greeter main.go
```

## Run

The server communicates over stdin/stdout, so an MCP client normally starts it. You can also start it yourself:

```bash
./mcp-greeter
```

It logs that it is ready and lists its tools and prompts.

## Example

Input of the `greet` tool:

```json
{ "name": "Stas" }
```

Output:

```json
{ "greeting": "Ćao Stas" }
```

These are the tool arguments and result only. The MCP client adds the protocol messages around them.

## Customize

- To change the greeting text or locale, edit the `SayHi` function in `main.go`.
- To add more tools, follow the pattern used for `greet` and register them with `mcp.AddTool`.

## License

Apache License 2.0. See [LICENSE](LICENSE).
