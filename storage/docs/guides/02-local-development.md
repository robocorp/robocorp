# Local development and authentication

`robocorp-storage` accesses Control Room Asset Storage over HTTPS. Running a
robot locally does not make storage local: it still needs a workspace, an API
endpoint and a valid run token. There is no file-based storage adapter like the
ones provided by `robocorp-vault` and `robocorp-workitems`.

## Connect to a workspace

In a Control Room run, the Robocorp Agent or Assistant supplies the connection
settings. For local development, use the
[Sema4.ai VS Code extension](https://sema4.ai/docs/automation/visual-studio-code/extension-features#connecting-to-control-room-vault)
or [RCC](https://sema4.ai/docs/automation/rcc/workflow) to obtain the workspace's
authorized development environment. The Vault connection settings from that
environment also work for storage, as described below. An ordinary local
`rcc run` does not by itself configure access to a workspace.

In VS Code, first use `Sema4.ai: Link to Control Room` to link your account,
then `Sema4.ai: Connect to Control Room workspace` and select the workspace.
Run the task through the extension so it receives the connection settings.
The access credential used to link the extension is not the run JWT that goes
in the storage environment variables.

With RCC 20.1.1 or later, use the `--robocorp` flag when working with Robocorp
tooling, as shown in the RCC workflow guide.

The library reads these variables when it first creates its storage client:

| Variable | Required value |
|---|---|
| `RC_WORKSPACE_ID` | The ID of the Control Room workspace containing the assets. |
| `RC_API_URL_V1` | The Control Room API base URL, for example `https://api.eu1.robocorp.com/v1/`. Use the endpoint for your workspace's region. |
| `RC_API_TOKEN_V1` | A run JWT authorized for that workspace, not a workspace API key or RCC access credential. |

If a primary value is empty or absent, the library tries these fallbacks:

- `RC_API_SECRET_HOST` supplies the endpoint when `RC_API_URL_V1` is missing.
  Legacy `robocloud.eu` and `robocloud.dev` hosts are adapted to the matching
  `robocorp.com` and `robocorp.dev` hosts, and `/v1/` is appended if needed.
- `RC_API_SECRET_TOKEN` supplies the token when `RC_API_TOKEN_V1` is missing.
  This is the same run token used for Vault; no token exchange takes place.
- `RC_WORKSPACE_ID` has no fallback.

Set the variables before calling storage functions. The client is cached, so
restart the robot after changing its connection settings. Do not copy run
tokens into source files, logs or version control; obtain fresh development
authorization when a token expires.

## Why a workspace API key fails

The library always sends `Authorization: Bearer <token>`. It does not choose an
authentication scheme based on the token, and it does not exchange an API key
for a run token.

A workspace API key uses the `RC-WSKEY` scheme with the Control Room API.
Putting that key in `RC_API_TOKEN_V1` or `RC_API_SECRET_TOKEN` sends it as a
Bearer token instead. This can produce HTTP 403 with `ERR_INVALID_ISSUER` or
`Not allowed issuer: null`, even though the key works in a direct API request
using `RC-WSKEY`. Regenerating the same kind of key does not fix that mismatch.

For this library, use a run JWT obtained through the authorized development
connection. To use a workspace API key directly, use the
[Control Room API](https://robocorp.com/api) with its documented authentication
scheme instead; the library currently has no API-key authentication option.

## Develop without Control Room

For unit tests that need no remote assets, mock the storage functions your
robot calls. The library does not support redirecting Asset Storage to a local
file by setting the Vault or Work Items adapter variables.

For checks against a real workspace, use separate development assets: local
runs can read, overwrite and delete assets in the selected workspace just like
Control Room runs. Asset Storage is intended for non-sensitive data; use Vault
for credentials and other secrets.

See [Handling different asset types](00-asset-types.md) for storage operations
and [Control Room connection settings](01-control-room-connection.md) for
request timeouts, retries and connection reuse.
