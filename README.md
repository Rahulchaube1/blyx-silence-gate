# Silence Gate

![Emperor penguin](vendor/silence_gate/assets/logo.png)

Use separate open and close amplitude thresholds to prevent chatter in an audio gate.

Audio, images and video · framework · 0.1.3

Framework bird: Emperor penguin.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-silence-gate](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-silence-gate.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-silence-gate)

## Drive the workflow

Start with `silence_gate_start()`. For each event call `silence_gate_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `silence_gate_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `silence_gate_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | configure | x>1 | quiet | set_open_level | x |
| quiet | sample | x>=r | passing | open_gate | r |
| quiet | sample | x<r | quiet | mute | r |
| passing | sample | x*2<=r | quiet | close_gate | r |
| passing | sample | x*2>r | passing | pass_audio | r |

Phase IDs in order from zero: idle, quiet, passing.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- configure 10 sample 9 sample 10 sample 6 sample 5
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo silence_gate@0.1.2
blyxc native-run silence_gate-demo/main.blyx
```

Install with `nest add silence_gate@0.1.2` and import `vendor::silence_gate::silence_gate`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/silence_gate/verify_install.blyx
```

On success it prints `silence_gate: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the package's state transitions, rejected inputs and replay.

To call the 14 checks from your own Blyx test program, import `vendor::silence_gate::verification` and call `silence_gate_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `silence_gate_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Resume a partially accepted event batch

Import `vendor::silence_gate::batch`. Pass the current state, an event list and a parallel numeric vector to `silence_gate_replay_chunk(state, events, values)`. The receipt is `[status, accepted, phase, saved, prior_action]`. Status 0 means every event was accepted. Status 1 identifies the first rejected event at the zero-based index `accepted`. Call `silence_gate_resume(receipt)` to recover the last accepted checkpoint, correct the failed event and submit the remaining input. Unequal input lengths return `[2, 0]`. Invalid starting states return `[3, 0]`.

Run `blyxc native-run vendor/silence_gate/batch_example.blyx` from an extracted Nest package. It accepts the `configure` event, stops at an unknown event and resumes from the checkpoint through `sample`. The final command is `close_gate`.

<!-- blyx-window-api -->
## Retry an overlapping event window

Import `vendor::silence_gate::window`. Start with `silence_gate_cursor()`, then pass the cursor, the first zero-based offset, the events and their values to `silence_gate_replay_window`. Store the returned cursor with your application checkpoint. Resending all or part of the same immutable stream skips every already accepted offset. Give each independent stream its own cursor.

The result contains status, the next absolute offset and the three fields of the framework's state. Status 0 accepts the window, 1 points to the first rejected event, 2 reports a gap and 3 reports an invalid range or unequal input lengths. Offsets fit exactly through 9,007,199,254,740,991. An invalid checkpoint yields an empty vector. The example replays 5 events twice and ends at offset 5 both times.
