# wlnest

Throwaway Wayland sessions for testing desktop apps, without touching your real desktop.
Run them on your own machine or in CI.

- `--niri` starts a nested niri as a window on your desktop, so you can watch it. This is the
  default when you're already on Wayland.
- `--sway` starts a headless sway with no display at all, for CI, SSH and VMs.

Clients run inside the session with its own `WAYLAND_DISPLAY`. Synthetic input, virtual pointers
and screenshots land there, never on your desktop.

```bash
wlnest up -- foot                  # start a session and a terminal in it
wlnest run zenity --question       # start more clients
wlnest type "echo hi"              # type into the focused window (wtype)
wlnest shot out.png                # screenshot the session (grim)
wlnest msg windows                 # niri msg / swaymsg, against the session
eval "$(wlnest env)"; my-app       # or point your shell at it
wlnest down                        # stop the compositor and everything in it

wlnest up -n ci --sway --size 1280x720   # several named sessions side by side
wlnest ls
```

State lives in `$XDG_RUNTIME_DIR/wlnest/<name>/`: pid, env, the generated config and the
compositor log. Pass `--config FILE` to use your own config. wlnest appends the one line it
needs to record the session's environment.

Requires bash, plus `niri` and/or `sway`. `grim` and `wtype` are only needed for `shot` and
`type`.

Notes:
- `down` kills only the process group wlnest started, never anything matched by name.
- niri applies the nested output's transform to output-bound virtual-pointer motion (the winit
  output is flipped vertically). Use the global virtual pointer (protocol v1) in nested niri, or
  clicks land mirrored.
- Headless sway uses the pixman renderer by default, so it works without a GPU. Set
  `WLR_RENDERER` to override it.

License: Apache-2.0.
