# Installation and updates

Install the separate Omarchical Impulse Runtime first, then run this element's
`bin/install`. The shared runtime's `bin/manage` owns reversible configuration
edits and notification handoff, but each element has its own rollback record.

Records and timestamped configuration backups live under
`~/.local/state/omarchical-impulse.installations/`, outside plugin discovery.
Installation substitutes only recognized old IDs, retaining inline settings and
layout positions. Unrelated plugins and newer settings are not restored from an
old whole-file backup. Existing unrelated plugin directories are never overwritten.

After every install/update/remove, both host and child are restarted using the
supported shell restarter. A changed host PID, ready child, matching source-build
identity, and selected element set are required before reporting success.

Only Control Center changes notification ownership. Removal reverses a notification
disable recorded by this installer. Existing disables are left alone. If migrating
an old installation, retain its original rollback record for pre-migration state.

Pulling files or running `rescanPlugins` by itself is not a supported code update.
Run `bin/install` again to apply and verify the update.
