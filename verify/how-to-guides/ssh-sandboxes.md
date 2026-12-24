---
description: Run Verify's agents on your own machines instead of Aviator's cloud sandboxes.
---

# Using your own sandboxes over SSH

Verify's agents run in cloud sandboxes that Aviator manages. If your code has to stay on your own infrastructure, you can have them run on your own Linux machines, which Aviator connects to over SSH.

Aviator can't build [previews](../concepts/previews.md) on SSH sandboxes. To have Verify check a running app, [register a preview](registering-an-external-preview.md) that you host.

## Prepare the machine

Each machine needs:

* An SSH server that Aviator can reach. For Aviator Cloud, allow connections from `34.127.109.72` and `35.247.14.14`. For a self-hosted install, allow them from your Aviator workers.
* Git with LFS support, and the Claude Code CLI.
* A dedicated user with only the permissions it needs, and your public key in its `authorized_keys`.
* A working directory that user can write to. Aviator clones each repository into `<working directory>/<repo name>`, and reuses a clone that's already there.

## Connect it to Aviator

1. Go to **Verify → Settings → Sandbox** and select **SSH Sandbox (Self-managed)**.
2. Paste the SSH private key, in OpenSSH, RSA or EC format. It's encrypted at rest and can't be read back.
3. Register each machine with the REST API, using a maintainer's API token:

```bash
curl -X POST https://api.aviator.co/api/v1/sandbox/ \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
      "hostname": "your-server.example.com",
      "port": 22,
      "username": "aviator",
      "working_dir": "/home/aviator/repos"
  }'
```

Register more than one machine to run work in parallel. Each hostname can be registered once.

## Manage machines

| Request | What it does |
| --- | --- |
| `GET /api/v1/sandbox/` | List your machines and their ids. |
| `PUT /api/v1/sandbox/<id>` | Change a machine. Send `"active": false` to stop using it, for maintenance for example. |
| `DELETE /api/v1/sandbox/<id>` | Remove a machine. |

## Self-hosted: run a sandbox beside each worker

On Kubernetes, you can run the sandbox as a sidecar container in each agent worker pod. Set these environment variables on the pods:

* `SSH_SANDBOX_SIDECAR_URL`: the sidecar's address as an SSH URL, such as `ssh://root@localhost:5454`. The user defaults to `root` and the port to `22`.
* `SSH_SANDBOX_SIDECAR_ROOT_DIR`: the working directory inside the sidecar.

Workers then use their own sidecar and ignore machines registered with the API.

## If it can't connect

* Connect by hand with the same hostname, port, user and key.
* Check the server's SSH log, usually `/var/log/auth.log` or `/var/log/secure`.
* Check that the user can write to the working directory and that the disk has space.
