# Network-isolated OpenCode VM — Ansible configuration example

Companion to TechBennet Article 1: **Running OpenCode in a Network-Isolated KVM Virtual Machine**.

**Untested reference material.** This is a self-contained, render-only example, not an installation or production hardening role. The article's configuration was deliberately incomplete and uses substituted addresses and ports. This example fills in proposed minimal configurations; it does not recover or claim to duplicate any omitted production rules.

## Structure

- `vars/example.yml`: sanitized example IPs, port numbers and other variables.
- `render.yml`: a local-only Ansible playbook, using built-in modules.
- `templates/`: libvirt network and VM interface fragment, nftables and systemd unit, NGINX, llama-server launch example, guest Netplan and OpenCode V2 JSON.
- `rendered/`: generated local output, ignored by Git.

If you ever choose to render the configurations, from this directory use:

```sh
ansible-playbook -i localhost, render.yml
```

The playbook does not use sudo, install dependencies, connect to a host or VM, modify system configuration, apply networking or firewall rules, create VMs, launch services, or run tests. It only writes files into a local `rendered/` directory. Do not override its execution target. It is intended to be included as a self-contained example in an existing Ansible repository.

## Example topology

```text
OpenCode guest (172.30.90.10/24, no configured gateway)
   -> isolated VirtIO/libvirt bridge (172.30.90.1)
   -> NGINX at 172.30.90.1:9001
   -> llama-server at 127.0.0.1:9000
```

There is no NAT, DHCP or DNS service in the virtual network definition. The guest is intended to have one interface. The host's dedicated nftables table allows the specific inference connection, drops other guest-to-host IP traffic, and drops host-routed traffic entering or leaving the bridge. Other host traffic is left to existing firewall policy. The optional host-initiated SSH reply rule is disabled by default; it is a proposed addition, not a recovered rule from the article. If enabled, it requires host SSH connections to originate from the configured bridge address.

NGINX forwards the chat-completions and model-list endpoints only, passes client authorization through, and returns 403 for other paths. The backend must be configured with its own authentication; the example launcher expects an existing restricted key file and the OpenCode example expects a key supplied separately via an environment variable. No keys or tokens are provided. Verify exact flags against the intended installed llama.cpp/OpenCode versions. The context/output limits are article examples, not automatically calculated; adjust to match the inference server. The illustrative launcher has no explicit context-size flag and is not a matching production inference launch configuration.

## Intended destination mapping (not installed by this playbook)

| Rendered file | Intended use / destination |
| --- | --- |
| host/libvirt/agent-isolated.xml | Network definition for a reviewed libvirt deployment |
| host/libvirt/vm-interface.xml | Interface fragment; not a complete domain XML |
| host/nftables/agent-guard.nft | /etc/nftables.d/agent-guard.nft |
| host/systemd/agent-guard.service | /etc/systemd/system/agent-guard.service |
| host/nginx/agent-inference.conf | NGINX server block inside an http context |
| host/llama-server/launch-example.sh | Reference launch command only |
| guest/netplan/99-agent-isolated.yaml | Guest static interface configuration, after reviewing merged Netplan |
| guest/opencode/opencode.json | OpenCode V2 provider example, merge with existing guest configuration |

## Before turning this into a deployment role

- Validate network addressing and name uniqueness, and the libvirt and guest network definitions. Review merged Netplan/cloud-init state, other NICs, routes, DNS, guest channels, shared mounts and device passthrough. The template does not remove existing routes or other interfaces.
- Confirm the nft table is exclusively owned by this configuration. The proposed file replaces only that table in a single transaction; never use it to replace a shared table. Review interaction with libvirt/UFW and other chains. A separate accept rule does not override a drop in another base chain. The host guard does not stop layer-2 traffic between other guests attached to the same bridge.
- Plan guard loading before starting the VM or proxy. The example boot ordering and reload behavior do not guarantee fail-closed startup on their own. If an unrelated service flushes nftables, the guard can disappear. Audit persistent service dependencies and firewall reloads.
- Ensure the proxy is bound only to the isolated bridge and that all actual inference and management listeners are expected. Confirm method restrictions, authentication, and rejection of unrelated endpoints. The HTTP proxy leg is not TLS protected.
- Install guest development dependencies before isolation. Do not add a default route merely to make provisioning convenient.
- If applying any of these manually later, arrange an independent console and rollback; check syntax before activation, and run functional and negative tests before relying on isolation.

No security audit is implied. No WireGuard or remote OpenCode management proxy (Article 2), file transfer utility (Article 4), actual infrastructure identifiers, secrets, or production inventory is included.

## References

- [Libvirt network XML](https://libvirt.org/formatnetwork.html)
- [Netplan YAML reference](https://netplan.readthedocs.io/en/stable/netplan-yaml/)
- [nftables atomic replacement](https://wiki.nftables.org/wiki-nftables/index.php/Atomic_rule_replacement)
- [NGINX HTTP proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [llama.cpp server](https://github.com/ggml-org/llama.cpp/tree/master/tools/server)
- [OpenCode](https://github.com/anomalyco/opencode)
