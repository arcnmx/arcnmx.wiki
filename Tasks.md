# Tasks

Tracking things that need doing, and ~~probably will~~ might be done eventually.

Sorted in a rough priority order?

- [x] recording stuff.rec
- [x] coc disable cursor hover
- [x] sort task list more
- [ ] set up audio pipelines
	- [x] stream
		- [x] dual audio for rhythm games?
	- [ ] pipewire config
		- [x] write UCM profiles
			- [x] S/PDIF device not showing?
			- [ ] Modifiers should show as profiles
		- [x] compile new "remap" plugin for old alsa, provide via ALSA_PLUGIN_DIR
		- [ ] move from session manager to wireplumber
			- [ ] lua events that propagate volume changes from virtual sinks to devices
			- [ ] disable monitor-volume on null sinks
		- [ ] rnnoise ladspa
		- [ ] webrtc pipewire
	- [ ] convert asound remap config into nix
	- [ ] write a paswitch replacement
		- should support source remapping as well as sinks
		- pipewire-specific doesn't even really matter?
	- [ ] find or write a new mixer for volume control
		- ncpamixer is crashy garbage, and even worse on pipewire
		- pavucontrol is invasive with how it monitors all streams for visual feedback, plus gui bad
		- pulse api is still probably ideal at this point?
- [ ] obs-nvfbc
	- [x] derivation
	- [ ] privdata
- [x] import djmax songlist into rhythmq
	- [ ] upload and enable all packs (in order)
- [ ] fix nixexprs-rust ci
- [ ] weechat buffer management/sorting/nav
- [ ] flickering monitor is annoying
	- monitor is unnecessary but ehh
- [ ] irc
- [ ] move from feh to imv
	- [ ] configure as a home-manager module
		- things like default scale settings?
	- [ ] decide on and config keybinds
	- [ ] resolve issue where it doesn't exit when its window is closed
	- [ ] filter out the silly tiff warnings
	- [ ] made an alias that always runs it in background?
- [x] fix nixexpr/actions failure
	- what package in cache is corrupt?
	- can it be worked around by changing the derivation?
- [ ] nnoiseless package that can be used to override rnnoise
- [ ] migrate server off DO
- [ ] set up more public sites
- [ ] disable twitch video autoplay
- [ ] make exmc:// URLs work
	- [ ] in urxvt
	- [ ] in firefox
- [ ] deploy qapi-rs update
- [ ] screenstub clipboard solution/support
- [ ] set up video pipelines
	- [ ] handycam
	- [ ] gstreamer jpeg truncate filter
		- or just fix the buggy v4l2 drivers?
	- [ ] looking-glass windows host app
		- [ ] cross-compile from nix
		- [ ] fix fbc rotation capture
		- [ ] restrict capture speed?
			- ensure host only captures as often as the client need new frames - assuming it doesn't already
	- [ ] ferry video out of obs without encoder
	- [ ] stream video tee and do more fanciness
		- gstreamer ipc? v4l2 loopback? pipewire link?
	- [ ] pipewire video?
- [ ] finish the silly nix drv rust parser
	- stop worrying about perfection and layers, just finish it!
- [ ] expand mumble rpc commands
	- alternatively add keybinds instead
	- bonus points for exposing all keybinds commands over rpc
- [ ] finalize mpd-youtube-dl
- [ ] tf-nix updates
	- [ ] fix bugs
	- [ ] move example away from DO
		- [ ] evaluate and decide on a better provider
	- [ ] update examples
	- [ ] support 1.0
- [ ] objective wakefulness testing
	- and other mood/sleep tracking indicators?
- [ ] firefox UI rewrite
- [ ] fix buggy zsh completion cursor positioning
- [ ] asset/inventory management system
- [ ] fix laptop audio
- [ ] investigate and try out org-roam

## Boring

More boring existence and organizational things.

- [ ] convert echo
- [ ] go to post office and pick up mail
- [ ] fix bios settings
- [ ] practice keyboard layout stuff
- [ ] soundproof door
- [ ] exercise routine
- [ ] write more status updates
- [ ] merge all this into taskwarrior
- [ ] address backlog of emails and records
	- set up a workflow and slowly work on this each day?
- [ ] take some time to learn basics of fd and sd
- [ ] consider re-enabling X compositor
- [ ] recycle old hardware
- [ ] fix glasses with super glue
- [ ] ctrl+scroll in urxvt is actually really useful
- [ ] set up dev cams?
- [ ] get/find extension cable for headset
	- either trrs or 2x trs cables
- [ ] investigate tmux alternatives
	- maybe abduco with `vim +term` and make it easy to reattach/list?
	- i3 export/reopen to save layouts
	- wezterm?
	- not so relevant until pandemic ends
- [ ] figure out vpn situation
	- not so relevant until pandemic ends

<!-- vim: :set signcolumn=no : -->
