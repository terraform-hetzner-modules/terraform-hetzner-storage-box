# `terraform-hetzner-storage-box` Architecture

One call manages one Storage Box and its subaccounts. A stable, non-secret map key identifies each
subaccount even when its password is unknown during planning. Each manual snapshot has its own module call.

## Coverage

This section describes what the module owns, and the generated [root](SCHEMA.md) and
[snapshot](../modules/snapshot/docs/SCHEMA.md) reports list the provider fields.

### Managed resources

| Resource                        | Where    | Purpose                                                              |
| ------------------------------- | -------- | -------------------------------------------------------------------- |
| `hcloud_storage_box`            | Root     | Manage storage, main account access and the automatic snapshot plan. |
| `hcloud_storage_box_subaccount` | Root     | Give a subaccount access to a directory on that box.                 |
| `hcloud_storage_box_snapshot`   | Snapshot | Capture a manual snapshot of an existing box.                        |

### Left out

- Passwords are excluded from outputs to avoid exposing credentials. They still persist in provider state.
- The box accepts initial public keys only. Replacing those keys through Terraform replaces the box, so later key changes belong on the box itself.

## Snapshot ownership

The box owns its automatic schedule. Manual snapshots are separate resources so callers can retain or remove
them independently of that schedule. A manual snapshot does not refresh when files change.
