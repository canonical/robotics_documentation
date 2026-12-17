# Known deviations: Tutorial 1 — Packaging our first ROS application as a snap

## Intended audience

This tutorial is meant for readers with **no prior snap knowledge** — it
introduces every snap concept from scratch. Do not report a step as a finding
simply because it explains or spells out basic snap commands; that hand-holding
is intentional.

However, **basic ROS 2 knowledge is assumed**. The tutorial does not explain ROS
2 concepts (nodes, topics, launch files, `colcon`, `ros2 launch`, etc.). A step
that relies on ROS 2 familiarity without explaining it is **expected**, not a
finding. Report a finding only if the missing knowledge is *snap-related* (which
the tutorial promises to teach) or if a step is wrong/misleading for a reader
who already knows basic ROS 2.

## Scope of known deviations

The following behaviours are **expected** and must **not** be reported as
findings when testing this tutorial. If the tutorial is later updated to fix
one of these, remove the corresponding entry.

## Shared-memory permission error is expected

When the strictly-confined snap runs, it prints errors such as:

```text
[talker-1] ... [RTPS_TRANSPORT_SHM Error] Failed to create segment ...: Permission denied -> Function compute_per_allocation_extra_size
[talker-1] ... [RTPS_MSG_OUT Error] Permission denied -> Function init
```

This is intentional: the tutorial itself documents this error and explains that
ROS 2 falls back to the UDP network transport and that messages are still
exchanged. The step **succeeds** as long as `Publishing: 'Hello World: ...'` and
`I heard: [Hello World: ...]` lines appear. Do not report the
`RTPS_TRANSPORT_SHM` / `RTPS_MSG_OUT` permission-denied errors as a problem.

## Workshop VM setup and LXD build backend

Testing runs inside a Workshop VM, which supports running LXD containers.
Use the **LXD backend**, not `--destructive-mode` or a fallback backend.

Before the first Snapcraft build, perform this predeclared automation setup
**inside the Workshop VM**, not on the host runner:

```bash
sudo snap install lxd
sudo lxd init --auto
sudo usermod -aG lxd "$(id -un)"
export SNAPCRAFT_BUILD_ENVIRONMENT=lxd
```

New group membership needs a fresh login shell. If the current shell cannot
access the LXD socket, run LXD commands through `sg lxd -c "..."` and build with
`sg lxd -c 'SNAPCRAFT_BUILD_ENVIRONMENT=lxd snapcraft pack'`.
Set `SNAPCRAFT_BUILD_ENVIRONMENT=lxd` for every Snapcraft build, including
commands executed in a new shell.

The tutorial invokes `snapcraft pack` without specifying a build backend.
Selecting LXD and performing the setup above are accepted automation
adaptations, not tutorial findings. Do not report a multipass-vs-LXD
difference or an "already installed" prerequisite as a finding.

Do not assume Docker networking workarounds or host-runner preparation apply
inside the VM. If LXD setup or a build fails, report the blocker rather than
repairing the environment or switching to destructive mode.

## Waiting for long-running builds

Each `snapcraft pack` build in this tutorial takes several minutes. Run
every build as a **single blocking foreground command** with a generous
shell timeout (about 30 minutes, e.g. `1800000` ms), not in the background:

```bash
cd ros2-humble-talker-listener-snap && SNAPCRAFT_BUILD_ENVIRONMENT=lxd snapcraft pack
```

If a build is already running in the background, wait for it with **one**
blocking command that returns when the build process exits, then inspect
its output:

```bash
tail --pid=<build-pid> -f /dev/null
```

Do not issue repeated placeholder commands (`true`, `sleep`, `exit 0`,
empty programs) while a build runs — they cost steps without checking
anything. One early look at the build output to confirm it started
correctly is acceptable.

## Output values that naturally vary

Do not report differences in the following, which vary between runs:

- Timestamps and message counters in talker/listener output.
- Snap revision numbers (for example `(x1)`, `(x9)`) and `refresh-date`.
- PIDs and unit suffixes in `snap logs` / `journalctl` output.
- The ordering of lines in `snap connections`, `snap info`, or `snap help`.
