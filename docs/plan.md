# Plan for the first version of API client

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `API client: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Requests live in fenced `http` blocks of a Markdown note or in a `.http` or
`.rest` file with `###` separators. Subset of the JetBrains and VS Code REST
client format: optional `# @name x` or `### x`; request line `METHOD URL`
(method optional, GET); header lines; blank line; body. File variables
`@name = value`, `{{name}}` substitution, then secrets from the sensitive
setting `secrets` (`KEY=value` pairs separated by `;`), plus `{{$timestamp}}`,
`{{$isoTimestamp}}`, `{{$uuid}}`, `{{$randomInt}}`. Method `GRAPHQL` posts
JSON `{ query, variables }` (variables: JSON object after a blank line).

Requests run with curl through `process` (the `network` permission only
reaches hosts fixed in the manifest): macos and linux `/usr/bin/curl`, windows
`C:\Windows\System32\curl.exe`. Arguments: `--silent --show-error --include
--max-time 25 --proto =http,https --request M --header "K: V" ...
--data-raw <body> -- <url>`. User text never lands where curl reads an option.
Bodies must be one line: JSON is re-serialised compactly, form bodies joined,
other bodies with line breaks give a clear error. At most 8 KiB per argument
and 64 arguments. Parse the `--include` output into status, headers, body.

Commands: load the requests of the current note (sidebar list plus one
dynamic command "send <name>" per request, at most 30, unnamed ones as
`METHOD path`); send all requests of the current note (in order, at most 10,
stop on a transport error); copy the last response; save the last response
below its request (managed fenced block, Markdown notes only); copy the last
request as curl. Sidebar: status, time, headers, pretty JSON body cut at
20,000 characters, secrets masked.
Settings: `secrets` (sensitive), `followRedirects` (boolean, default false),
`timeoutSeconds` (number 1 to 25).
Permissions: commands, sidebar, note-events, workspace-write, clipboard-write,
process.
Not yet possible: a request editor with tabs and history, "send the request
under the cursor", bodies with raw line breaks, over 8 KiB, or binary (no
stdin), streaming, WebSocket, gRPC, responses over 1 MiB or 30 seconds.
