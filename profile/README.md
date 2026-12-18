# OpenEmployeeAI

**Project owner: [Perirun](https://perirun.com).** · [Try the approval example](https://landing-openemployeeai.vercel.app/#example)

Where should an AI employee stop and ask before it acts? OpenEmployee is an open-source design for giving each tool call its own execution and approval boundary.

Consider an employee that prepares an email. Drafting the message and sending it are different decisions. In our design, the workflow checks policy and obtains any required approval **before** scheduling the send. Each MCP tool call runs as a separate Temporal Activity named `mcp__<server>__<tool>`. Workflow history stores a credential reference, not the credential.

**Status:** Architecture and repository scaffolds. The implementation is in progress, not a production release.

[Read the architecture](https://github.com/OpenEmployeeAI/open-employee/blob/main/docs/architecture.md) · [See the roadmap](https://github.com/OpenEmployeeAI/open-employee/blob/main/docs/launch-plan.md) · [Suggest a change](https://github.com/OpenEmployeeAI/open-employee/issues)

## Find your starting point

| Repository | Scope |
| --- | --- |
| [Project hub](https://github.com/OpenEmployeeAI/open-employee) | Architecture, roadmap and contribution guide. |
| [Core](https://github.com/OpenEmployeeAI/open-employee-core) | Temporal workflows and isolated MCP calls. |
| [Identity](https://github.com/OpenEmployeeAI/open-employee-identity) | Actor, policy and credential references. |
| [Connectors](https://github.com/OpenEmployeeAI/open-employee-connectors) | Interfaces between the runtime and tools. |
| [Operator UI](https://github.com/OpenEmployeeAI/open-employee-ui) | Plans for approvals and a workflow timeline. |
| [Examples](https://github.com/OpenEmployeeAI/open-employee-examples) | Proposed employee definitions and scenarios. |

## Help shape the design

What should happen if an email provider accepts a send but the worker stops before it records the result? [Open a design discussion as an issue](https://github.com/OpenEmployeeAI/open-employee/issues) with the failure case and the behavior you would expect. Please use synthetic examples, not real messages or credentials.
