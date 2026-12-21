# Media Runtime capability review

Reviewed 2026-12-20. These are candidates for evaluation. Existing behavior in the [README](../README.md) remains the baseline. No release is assigned.

Media Runtime owns admission, durable execution, storage and verified delivery. The caller chooses the creative intent and approves work. Media Engine executes one supported attempt.

## Work list

- [ ] **1. Inventory** Expose worker, protocol minor, bundle digest, backend, device, supported operations and limits together. Reject a recipe requiring a newer minor before queuing.

- [ ] **2. References** Extend durable PNG inputs to typed masks, style and character references, clips, audio and stems as negotiated. Verify ownership, format, duration and hashes before dispatch.

- [ ] **3. Staged recipes** Let callers reuse an approved intermediate for variants, keyframes, inpainting, upscale or a revised section. Pin seeds and parameters. A restart must preserve accepted stages without regenerating them.

- [ ] **4. Capacity** Report free slots, memory estimates and queue delay per pool. Exercise cancellation, reconnect and priority under simultaneous interactive and background requests without silently substituting workers.

- [ ] **5. Streaming** Evaluate bounded live accompaniment and voice sessions separately from file jobs. Specify backpressure, interruption, expiry and opt-in recording before admitting live audio.

- [ ] **6. Evidence** Commit the output manifest with input hashes, model and engine versions, requested and effective settings and original output hashes. Preserve C2PA metadata where available and flag transformations that invalidate it.

- [ ] **7. Inspection** Offer authorized progress and artifact references for long tasks. Replay events after disconnect and enforce namespace isolation for previews, downloads and exports.

## Closing an item

Record the tested version, environment, evidence link and result for each item. Mark it verified, proposed, deferred or declined with a reason. Split implementation work into focused issues. Recheck affected results when a dependency or contract changes.
