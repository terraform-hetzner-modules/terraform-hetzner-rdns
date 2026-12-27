# `terraform-hetzner-rdns` Architecture

One call manages reverse DNS entries for IPv4 and IPv6 addresses. Each key in `entries` identifies one
Terraform resource. Each address should have one owner for its PTR record.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource      | Where | Purpose                                                                                           |
| ------------- | ----- | ------------------------------------------------------------------------------------------------- |
| `hcloud_rdns` | Root  | Set a PTR hostname on an address belonging to a server, Primary IP, Floating IP or Load Balancer. |

### Left out

- Forward DNS belongs to the zone owner. The address owner can set a PTR record without controlling the hostname's zone.
- A null PTR value cannot request a reset because the resource requires a hostname. Removing the entry lets the provider reset the pointer.
