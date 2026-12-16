# One owner for an embedded display and case hardware

*A hardware-resource lifecycle case study, not a deployment recipe or release of the application.*

A touchscreen appliance can look responsive at first while slowly accumulating hardware handles or background workers. The problem is not necessarily the drawing code. When multiple UI actions and periodic status updates independently open or use a shared peripheral, resource lifetime and contention become difficult to reason about.

A useful design is to give the shared hardware a clear owner and make rendering requests separate from opening the device.

## A practical ownership model

- Keep peripheral access behind a small adapter rather than scattering hardware operations across screens.
- Serialize accesses to shared case hardware. Release the lock even when a hardware call raises an exception.
- Open the OLED interface once for the lifetime of the active session, reuse it across rotations and overrides, and close it once when the session ends.
- Stop the controller explicitly during shutdown and bound any wait for a worker. Leave optional background work disabled when the corresponding device is not in use.
- Treat a temporary user-selected message as an override with a defined expiration. Replace a stale override rather than queueing every request indefinitely.
- Separate read-only telemetry from actual actuator-control permissions; a temperature or fan-status display need not be able to alter fan behavior.

For example, a rotating status screen can request a new frame from a renderer while the hardware adapter holds the single active session. The next screen is just another frame, not another device opening. If the transport fails, define the recovery policy explicitly; do not quietly leak a handle or spin without a bound.

## Test the lifecycle without a physical device

A fake device can count opens, closes and frame writes. It can also deliberately fail during an access to check that subsequent calls still acquire the lock. The following describes test intent, not a vendor API:

```text
start controller       -> opens = 1
rotate many frames     -> opens = 1, writes increase
apply temporary frame  -> latest override wins
expire override        -> normal rotation resumes
stop controller        -> closes = 1
```

Add tests for optional hardware absent or disabled, concurrent requests, bounded shutdown, display-format conversion and a failed operation releasing its lock. Keep the fake interface independent from the graphical UI so the core tests can run on ordinary development machines.

## Pair tests with observations on real hardware

On an actual Raspberry Pi 5 touchscreen appliance, the adopted production application passed a ten-minute resource-stability observation. Its documented stable idle baseline after standalone deployment was 23 file descriptors, 13 threads and one active I²C descriptor. Those are measurements for one configuration; they are not targets every appliance should match. Compare counts against your own baseline across repeated rotations, launches, exits and reboots. A baseline that rises with every cycle is a useful signal even if no error appears in the interface.

A historically verified hardware configuration combined a small DSI touchscreen, a case OLED and LEDs, a graphical control application and separately installed vendor hardware support. The lifecycle tests were designed to reduce the need for physical hardware during development, but physical validation remained essential for rendering, touch input, display startup ordering and recovery.

## Limits and lessons

The project still has documented brightness-after-wake and extended-idle wake defects. A bounded resource observation does not prove month-long reliability. Nor does successful display ownership justify embedding privileged service configuration or patching another application's installed binaries. Integration and hardware fixes should be separate tasks.

For reuse, publish the design and synthetic tests first. A general-purpose adapter or controller would need a public dependency contract, redistribution-rights review, portable paths, clean fixtures and explicit supported hardware. This case study does not redistribute the vendor SDK, private deployment files or application code.
