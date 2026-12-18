# ByteDeskAI · Agent ACP Transport

<img align="right" width="200" alt="Codex at ByteDesk HQ" src="./codex.png">

Connect a Go application to a local coding agent over standard input and output.

[Explore this tool](https://bytedesk.ai/open-source/agent-acp-transport) · [ByteDeskAI open source](https://bytedesk.ai/open-source)

## Client example

A desktop editor needs to cancel a long request without losing the next response.

Codex uses the Agent Client Protocol transport to keep requests, cancellations and replies associated with the right session.

<br clear="right">

## Work with this fork

```sh
git clone https://github.com/ByteDeskAI/agent-acp-transport.git
cd agent-acp-transport
```

See the [technical guide](../README.md) for prerequisites and usage. This fork keeps the upstream package names and protocol identifiers for compatibility. Published packages and hosted services referenced in the technical guide belong to their respective maintainers.

## Source and license

ByteDeskAI edition of [Helms-AI/agent-acp-transport](https://github.com/Helms-AI/agent-acp-transport), based on [176ae013c](https://github.com/Helms-AI/agent-acp-transport/tree/176ae013c3f0a35b09b393ff09d800add4f86a48). The original [Apache 2.0 license](../LICENSE) and copyright notices are preserved. See [upstream sources](../UPSTREAM.md).

ByteDeskAI added the project presentation, character artwork and client example. ByteDeskAI branding identifies this fork.
