# Upgrading `terraform-hetzner-rdns`

This module requires Terraform or OpenTofu `>= 1.7` and `hetznercloud/hcloud ~> 1.70`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep the map keys in `entries` stable so each PTR record keeps its Terraform address.

The upgrade steps have not been tested in a live Hetzner project.

## From v1 to v2

| v1                            | v2                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------- |
| Engine `>= 1.0`               | `>= 1.7`                                                                                          |
| `hetznercloud/hcloud ~> 1.49` | `hetznercloud/hcloud ~> 1.70`                                                                     |
| Untyped `entries`             | Use a map of objects with a `dns_ptr` hostname and an `ip_address` string.                        |
| Unchecked address             | Supply an IPv4 or IPv6 address without a CIDR prefix.                                             |
| Unchecked target IDs          | Provide exactly one numeric `server_id`, `primary_ip_id`, `floating_ip_id` or `load_balancer_id`. |

Fix missing or conflicting targets before planning. An entry with the same key keeps its address
`hcloud_rdns.current["<key>"]`. All output maps keep their names and keys. No state move is needed.
Expect no changes for valid entries. Stop if the plan replaces a record or resets an existing PTR value.
