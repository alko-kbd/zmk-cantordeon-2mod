# zmk-cantordeon-2mod

ZMK-based handwired Modular Cantordeon keyboard

Keyboard Maintainer: [alko](https://github.com/alko-kbd/zmk-cantordeon-2mod) [alko-kbd@alk0.ru](mailto:alko-kbd@alk0.ru)

Web Site: [cornedeon.ru](https://cornedeon.ru)


![Cantordeon_2mod](pics/cantordeon-2mod.jpg)

[Keymap](pics/cantordeon-keymap.svg)


## Local build

Prepare build environvent (devcontainer) as described in ZMK docs.

~# cd zmk-workspace/zmk

~zmk-workspace/zmk# git clone https://github.com/alko-kbd/zmk-cantordeon-2mod

~zmk-workspace/zmk# cd ..

~zmk-workspace$ devcontainer exec --workspace-folder ./zmk /bin/bash

#workspaces/zmk# ./zmk-cornedeon-2mod/build.sh <left|right_tps43_central>
