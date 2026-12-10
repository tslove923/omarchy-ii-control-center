# Omarchical Impulse Control Center adapter

Preserve the actual upstream Illogical Impulse UI and original icon. Do not
replace it with an imitation. The upstream vendor tree and native bridges now
live in sibling `omarchical-impulse-runtime`; follow its AGENTS.md when editing
those sources. This repository is only the Omarchy bar adapter and runtime CLI
routing. MPRIS and Workspaces do not depend on this element.

Only this element hands notification ownership over from Omarchy. Never kill an
unrelated daemon. Preserve config, user data, existing positions and inline
settings. Use the runtime's bin/manage for installation/removal/update so a
rescan cannot be reported as a verified QML update. A fresh host PID and matching
child source-build identity are required. Backups stay outside plugin discovery.

Run wrapper-smoke.sh on an isolated surface and runtime source/profile/lifecycle
checks before deployment. Keep installed bytes distinct from candidate tests.
