# Gears.Connectors.Sftp

Use folders on SSH servers, such as Linux servers and NAS boxes, as connected storage in Gears.

This is the SFTP connector for Gears, a self-hosted low-code builder for data-driven applications.
It ships with Gears, so there's nothing to install.

> Early and actively evolving, so it may change. It targets `net10.0`.

## What it adds

- **Storage:** a folder on an SSH server, with the server's host key pinned.
- **Folder picker:** choose the folder from a list.

## Credentials

Add one to the project's Vault:

| Credential | Description |
| --- | --- |
| **SFTP password** | A user and password on the server. |
| **SFTP key** | A user and private key on the server. |

## Building from source

```bash
dotnet build
dotnet test --project tests/Gears.Connectors.Sftp.Tests
```

Some tests start a server in Docker, and are skipped without it.

It's built on [Gears.Core](https://github.com/TernaryTech-io/Gears.Core), at the version `GearsCoreVersion` sets in
`Directory.Packages.props`. It uses [SSH.NET](https://github.com/sshnet/SSH.NET).

## License

[Mozilla Public License 2.0](https://github.com/TernaryTech-io/Gears.Connectors.Sftp/blob/main/LICENSE). Dependencies keep their own licenses.
