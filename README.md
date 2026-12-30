# FRWDeployments

An industry-agnostic, hosted MCP solution generator that turns company data and a
confirmed problem brief into a ready-to-use proposal, plan, report or action list.

Customers use their existing MCP-compatible AI client. No custom web portal is
required.

## Status

**Architecture and planning stage.** This repository starts fresh with the target
architecture and project description only. There is no runnable MCP server yet.
The previous implementation and its history are retained in a separate private
repository; they are not part of this codebase.

## Architecture

- [Architecture in English](architecture/architecture.html)
- [Arkkitehtuuri suomeksi](architecture/arkkitehtuuri.html)

Both documents contain the system overview and a detailed diagram of manual
imports, read-only integrations and their separate authorization requirements.
GitHub displays HTML as source: download the file and open it in a browser to view
the diagrams. The diagrams and styles are embedded in the file; Google Fonts are
optional, with system-font fallbacks.

### Core workflow

1. **Authorize access:** the customer's AI client accesses the hosted MCP service
   through OAuth 2.1.
2. **Provide context:** import text or files, or connect an explicitly authorized
   read-only source such as GitHub.
3. **Define the problem:** a conversational wizard captures goals, constraints and
   missing information. The user confirms the structured brief.
4. **Generate a solution:** combine the confirmed brief with relevant company data
   and return a concrete output with source references and explicit uncertainties.
5. **Review and retain:** store the brief and output separately for each company.
   The user reviews the result; nothing is sent or executed automatically.

### Three MCP capabilities

| Capability | MCP interface | Responsibility |
| --- | --- | --- |
| Import tools and source reader | Tools / Resources | Receive user-supplied material or read bounded data from an authorized source. |
| Problem-definition wizard | Prompts / Tools | Guide clarification and validate the user-confirmed problem brief. |
| Solution generator | Tools | Compose, validate and persist a source-grounded result. |

### Two context routes

- **Manual import:** pasted text or file contents reach an MCP import tool and
  become the wizard's context. A chat attachment does not automatically reach the
  MCP server: the AI client must forward its contents, or a protected upload
  mechanism must be provided.
- **Read-only integration:** a connector reads selected repositories, folders or
  records using source-specific credentials and preserves provenance. It never
  writes to the source system.

### Two separate authorization grants

- **MCP service authorization:** OAuth 2.1 grants the AI client scoped access to
  the service. It does not grant access to company data sources.
- **Source authorization:** the user separately authorizes access to a source,
  for example through a GitHub App with read-only repository permissions.
  Credentials are protected, kept out of prompts and model context, and scoped to
  the correct company. MCP access tokens are not forwarded to source systems.

## First MVP

Keep the first implementation narrow:

- One import route or data source.
- One problem-definition wizard.
- One solution type.
- Official TypeScript or Python MCP SDK.
- Streamable HTTP transport and OAuth 2.1 authorization.
- Interface testing with MCP Inspector, plus authentication and capability checks
  in the selected AI client.

The first data source, use case, SDK language and AI execution location remain
open decisions. The solution may be drafted by the customer's language model and
validated by the service, or generated through a server-side AI call. Company
data must only be sent to a model under an agreed data-processing arrangement.

Custom portals, MCP Apps forms and a broad connector catalog are outside the first
MVP.
