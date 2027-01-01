# ABAP AI Bridge: Installation with ABAP Cloud only

The parts of the [ABAP AI Bridge](https://github.com/abap-ai-bridge/ai-bridge-base) that are written in ABAP Cloud, without any Standard ABAP. This repository holds only the [description](installer/installation-descriptor.json) for the [abapgit-installation-kit](https://github.com/brandeis-consulting/abapgit-installation-kit), no ABAP code.

**Status: nothing of this has ever been installed or run in a cloud system.** The code is checked against ABAP Cloud with abaplint only. In development, not for production.

| Repository | Package | Content |
| --- | --- | --- |
| [ai-bridge-base](https://github.com/abap-ai-bridge/ai-bridge-base) | `ZAIB_BASE` | tools, authorization, audit |
| [ai-bridge-mcp](https://github.com/abap-ai-bridge/ai-bridge-mcp) | `ZAIB_MCP` | MCP protocol |
| [ai-bridge-agent](https://github.com/abap-ai-bridge/ai-bridge-agent) | `ZAIB_AGENT` | ABAP calls a language model |
| [ai-bridge-fiori](https://github.com/abap-ai-bridge/ai-bridge-fiori) | `ZAIB_FIORI` | maintenance apps and HTTP entry point |

What is missing compared with S/4HANA on-premise: **ABAP cannot call a language model**, because there is no destination and no API key for ABAP Cloud yet. AI clients that call tools in the system are the purpose of this edition.

## Which system do you have?

| System | Way |
| --- | --- |
| SAP BTP ABAP environment, S/4HANA Cloud Public Edition | **The kit does not run there.** Install [by hand](#by-hand) |
| S/4HANA from 2023 on, on-premise or private cloud, where only ABAP Cloud is allowed | [with the kit](#with-the-kit) |
| S/4HANA from 2023 on without this rule | use [ai-bridge-s4-install](https://github.com/abap-ai-bridge/ai-bridge-s4-install) |

### By hand

Connect the four repositories one after another with abapGit in ADT, in the order of the table above and each with its own package. Pull and activate each one before the next. The names and the order are the same as in the description. Nobody has tried this yet.

### With the kit

1. Install the kit as its [quickstart](https://github.com/brandeis-consulting/abapgit-installation-kit#quickstart-install-a-project) describes. It needs the developer version of abapGit.
2. Create the root package, for example `ZAIB`, with language version *ABAP for Cloud Development*.
3. Start `ZAIK_INSTALL_AND_REPAIR` with the entry repository `https://github.com/abap-ai-bridge/ai-bridge-cloud-install` and choose **Load**.
4. Enter the root package and your workbench request.
5. Make a test run, read the critical steps, then run all steps.

Then continue with the [apps](https://github.com/abap-ai-bridge/ai-bridge-fiori#app-for-tools-and-access-points) and the [HTTP entry point](https://github.com/abap-ai-bridge/ai-bridge-fiori#http-entry-point).

Demos and the tools for test users are not part of it, because they do not belong in a productive system. See [all repositories](https://github.com/abap-ai-bridge/ai-bridge-base#repositories).

## License

Apache License 2.0
