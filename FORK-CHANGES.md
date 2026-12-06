# Changes compared to upstream

Upstream: `mangowm/mango`, branch `wl-only` (last shared commit `76b97aa9`,
"opt: capture bar only in its tag in wsov").

This fork (`toki83w/mango`, branch `wl-only`) adds the following on top of it.

| Commit     | Summary                                                           |
| ---------- | ----------------------------------------------------------------- |
| `860d182e` | fix: keep idle inhibited when a client replaces its inhibitor     |
| `0bd5a042` | pkg: add Arch PKGBUILD for the wl-only fork                       |

## Idle inhibitor fix (`860d182e`)

Files: `src/manage/misc.c`, `include/mango/manage/misc.h`.

**Symptom:** Chromium-based browsers (e.g. Vivaldi on Wayland) playing a video
in a visible window did not prevent idle. Idle managers using
`ext_idle_notifier_v1.get_idle_notification` (which respects inhibitors) still
received `idled`. Inhibiting only started working after something called
`arrange()`, e.g. a tag switch.

**Cause:** the browser replaces its inhibitor on the same surface by creating
the new `zwp_idle_inhibitor_v1` first and destroying the old one afterwards.
When the old one was destroyed, `check_idle_inhibitor()` skipped every
inhibitor whose root surface matched the destroyed one. That also skipped the
new, still valid inhibitor, so mango set the idle notifier to "not inhibited".
Nothing re-evaluated the state until the next `arrange()`.

**Fix:** `check_idle_inhibitor()` now takes the specific
`struct wlr_idle_inhibitor_v1 *` to exclude instead of a surface. Each
inhibitor gets a small per-inhibitor destroy listener that remembers its
inhibitor (wlroots passes only the surface as signal data), so only the
inhibitor actually being destroyed is skipped. Other inhibitors on the same
surface still count. Behavior of `idle_inhibit_ignore_visible`, the visibility
check (`tree->node.enabled`, `animation.tagouting`) and the keep-inhibit timer
is unchanged.

