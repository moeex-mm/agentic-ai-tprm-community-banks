# Scoping the Credentials Agents and Tools Use

**Status:** Draft for v0.2, proposed as a new part of the [risk mapping](v0.1-risk-mapping.md)
**Contributed by:** Kamalakannan Ayyau ([kamal1910](https://github.com/kamal1910))

Prompt injection cannot yet be fully prevented (see stage 3 of the risk mapping). What a bank can control is **what an agent or tool is able to do when it is tricked**. That is decided almost entirely by the credential it holds. A hijacked agent with a narrow, short-lived credential can do little; one with a user's full access or a shared service account can do everything that access allows.

This part sets out what a well-scoped credential looks like, how to check it at each stage of the proposed guidance, and how to apply it to open-source MCP servers that have no vendor.

## What a well-scoped credential looks like

| Property | What it means | Main risks reduced |
| --- | --- | --- |
| **Own identity** | Each agent, and each MCP server that calls other systems, has its own identity. No shared user accounts or shared service accounts. | ASI03 Identity and Privilege Abuse |
| **Task scope** | The credential covers only the tools, data and actions the task needs, not everything the user or the agent could do. | MCP02 Privilege Escalation via Scope Creep; ASI02 Tool Misuse and Exploitation |
| **Short life** | Minutes or hours, not months. Expiry does the work, so the bank is not relying on someone remembering to revoke. | MCP01 Token Mismanagement and Secret Exposure |
| **Named recipient** | The credential says which server it is for, and other servers refuse it. A token captured at one tool cannot be replayed at another. | MCP07 Insufficient Authentication and Authorization |
| **Narrows at every hand-off** | When an agent passes work to another agent, or an MCP server calls another system, the credential it passes on is never broader than the one it received. The user's full token is never passed through. | ASI07 Insecure Inter-Agent Communication; ASI08 Cascading Failures |
| **Traceable** | Every call can be traced back to the user who started the task and to each agent and tool in between. | MCP08 Lack of Audit and Telemetry; ASI10 Rogue Agents |

These properties also help with the three-condition test for read-only tools (customer data, untrusted input and any outbound path): an agent whose credential cannot reach an email, web or payment tool cannot use one to send data out.

## Minimum by risk tier

| Tier | Minimum credential practice |
| --- | --- |
| Lower risk | Own identity; scope limited to the tool's purpose; secrets kept out of prompts, code and agent memory |
| Higher risk | All of the above, plus: lifetime of one hour or less, named recipient, narrowing at every hand-off, and per-call logs that show the originating user |

## By stage of the proposed guidance

| Guidance stage | What to check |
| --- | --- |
| **1.i Inventory** | For each agent and tool, record the credential it uses: whose identity, what scope, how long it lives, and which other systems it can be passed on to. |
| **2.i Due diligence** | Ask: Does the tool accept a credential scoped to one task, or does it need broad access? How long do its tokens live? Does it check that a token was issued for it? Does it pass the user's token on to other services? Does it store long-lived secrets, and where? |
| **2.ii Contracts** | For higher-risk tools: notice before the tool requests new permissions; support for short-lived, scoped credentials; no retention of bank credentials beyond the session. |
| **2.iii Ongoing monitoring** | Alert on credentials used outside their scope, used after the task ended, presented to a server they were not issued for, or used by an agent other than the holder. |
| **2.iv Termination** | Short-lived credentials leave little to revoke. Revoke and rotate any standing credentials, and confirm the provider deletes stored tokens. |
| **3. Residual risk** | Record what scoping does not cover: an agent can still misuse access that is inside its scope. Human approval remains the control for moving money and changing customer records. |

## Open-source MCP servers

An open-source server has no vendor to answer a questionnaire, but **the bank issues the credential it runs with**, so the bank controls its reach regardless of who wrote the code. Treat it as software the bank runs:

1. Give it a dedicated identity whose scope covers only the tools the bank has approved, never the user's own token.
2. Use short-lived credentials and name the server as the recipient.
3. Run it sandboxed, with outbound network access limited to the systems its tools need.
4. Pin the version, and treat any change to its tool descriptions or requested permissions as a trigger to reassess (MCP03 Tool Poisoning).

## Where the standards are

- **Named recipient:** OAuth resource indicators ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707)), used by the [MCP authorization specification](https://modelcontextprotocol.io/specification/latest/basic/authorization), which also tells servers not to pass client tokens through to other services.
- **Narrowing at one hand-off:** OAuth token exchange ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)), where the identity provider issues a narrower token for the next hop.
- **Chains of more than one hand-off** (agent to agent to tool) are not yet well covered: most identity providers record a single actor. Signed delegation chains, where each hand-off is signed and can only narrow, are one approach being explored; [AgentDelegation](https://github.com/kamal1910/agent-delegation-dotnet) is an open-source example. *(Disclosure: the contributor of this section maintains it.)*

Small institutions should not need to build any of this. The practical ask is that vendors and agent platforms support short-lived, scoped, recipient-bound credentials, and that the bank checks for them at due diligence.

## Disclaimer

This section is part of an independent community project, not legal or regulatory advice. It is not affiliated with or endorsed by any regulator, OWASP, or the contributor's employer.
