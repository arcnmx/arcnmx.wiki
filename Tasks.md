# Tasks

Tracking things that need doing, and ~~probably will~~ might be done eventually.

## Tags

- boring: existence and organizational things
- pandemic: irrelevant before outside exists again
- help: could be done by anyone

## Priority

- [ ] organize some boxes {boring}
- [x] gstreamer readonly buffer element to prevent v4l2src buffers from being reused
- [ ] recycle old hardware {boring}
- [x] finish nix drv rust parser
- [x] fix laptop audio
- [ ] migrate server off of DO
- [ ] objective wakefulness testing
	- and other mood/sleep tracking indicators?

## Things

Roughly sorted by priority.

- [ ] fix xbox controller on guest
- [ ] report spectrum issues
	- crash
	- usb cuts in and out
	- no input switching
- [x] unbox the box
	- [x] clean paw prints off
	- [x] swap dp cable for hdmi
	- [x] investigate DDC input switching
- [x] unbind `^C` in normal mode
- [x] fix imv [event loop](https://github.com/eXeC64/imv/blob/master/src/x11_window.c#L333) not handling window close events {help}
- [x] finish move to polybar
- [ ] looking-glass windows host app
	- [x] cross-compile from nix
	- [ ] fix fbc rotation capture {help}
		- works enough for my purposes, but not a proper fix
	- [x] restrict capture speed
		- ensure host only captures as often as the client need new frames - assuming it doesn't already
	- [x] support capture scale {help}
- [ ] firefox UI rewrite
- [ ] urxvt ctrl+scroll binding/speed
	- [ ] add to browser?
- [ ] move to wireplumber
	- [ ] convert json to lua tables {help}
	- [ ] lua events that propagate volume changes from virtual sinks to devices
	- [ ] disable monitor-volume on null sinks
- [ ] pipewire ladspa/rnnoise setup
- [ ] pipewire webrtc
- [ ] finalize mpd-youtube-dl {help}
- [ ] deploy qapi-rs update
	- [ ] test new codegen with screenstub
- [ ] tf-nix updates
	- [ ] fix bugs
	- [ ] move example away from DO
	- [ ] update examples
	- [ ] flakeify?
- [ ] screenstub clipboard solution/support {help}
- [ ] screenstub complete xinput support {help}
- [ ] set up more public sites (dj, status, stream, monitoring)
- [ ] irc
	- [ ] heisenbridge
- [ ] configure imv via home-manager (keybinds, default scale, etc)
	- [x] make an alias that always runs it in background
- [ ] fix stream encode options {boring}
	- [ ] validate av sync
	- [ ] validate handcam vs game video sync
	- [ ] framedrops
- [ ] investigate and try out org-roam
- [ ] figure out layout
- [ ] find a decent ios matrix client {boring, help}
- [ ] look into network issues again {boring}
- [ ] decent terminal mirroring setup {boring}
	- compare tty-share vs warp vs upterm vs tmate vs ttyd vs wetty and gotty?
- [ ] figure out max ddr4 speed (4400?) {boring}
- [ ] merge all this into taskwarrior {boring}
- [ ] set up dev cams {boring}
- [ ] finish moving disks around {boring}

## Ignore

A wishlist of nice-to-haves and things to eventually fix?

- [ ] organize overflowing/unsorted neat list
- [ ] ALSA UCM modifiers should show as pipewire profiles
- [ ] write or find a paswitch replacement
	- should support source remapping as well as sinks
	- pipewire-specific doesn't even really matter?
	- pipewire might have an auto-move follow-default behaviour?
- [ ] find or write a new mixer for volume control {help}
	- look into pulsemixer again!
	- ncpamixer is crashy garbage, and even worse on pipewire
	- pavucontrol is invasive with how it monitors all streams for visual feedback, plus gui bad
	- pulse api is still probably ideal at this point?
- [ ] obs-nvfbc
- [ ] rhythmq alerts / stream notifs
	- is just a GET? not json though .-.
- [ ] nnoiseless package that can be used to override rnnoise {help}
- [ ] make emxc:// URLs work in firefox {help}
- [ ] expand mumble rpc commands {help}
	- alternatively add keybinds instead
	- bonus points for exposing all keybinds commands over rpc
- [ ] fix xdg-open
- [ ] Ryzen SMU overclock tool
	- [ ] determine whether curve optimizer affects manual oc mode too
	- [ ] test cpu clocks
- [ ] fix buggy zsh completion cursor positioning
- [ ] asset/inventory management system
- [ ] gstreamer programmable pipeline
	- [ ] change encoding quality (or move to gpu) when system overloaded
- [ ] feed video from gst into obs
	- or just stop using obs entirely?
- [ ] pipewire video
- [ ] fix alsa index reorder {boring}
- [ ] automate video deletion/cleanup {boring}
- [ ] get more usb ports for power {boring}
- [ ] soundproof door {boring}
- [ ] investigate tmux alternatives {boring, pandemic}
	- maybe abduco with `vim +term` and make it easy to reattach/list?
	- i3 export/reopen to save layouts
	- wezterm?
- [ ] figure out vpn connectivity {boring, pandemic}
- [ ] support multichannel flv audio
- [ ] track rhythm game songs and auto-mute second channel

<!-- vim: :set signcolumn=no nonumber norelativenumber cmdheight=1 : -->
