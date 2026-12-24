# fk-sddm

[![IRC Network](https://img.shields.io/badge/irc-freenode-blue.svg "IRC Freenode")](https://webchat.freenode.net/?channels=sddm)

SDDM is a modern display manager for X11 and Wayland sessions aiming to
be fast, simple and beautiful.
It uses modern technologies like QtQuick, which in turn gives the designer the ability to
create smooth, animated user interfaces.

SDDM is extremely themeable. We put no restrictions on the user interface design,
it is completely up to the designer. We simply provide a few callbacks to the user interface
which can be used for authentication, suspend etc.

To further ease theme creation we provide some premade components like a textbox,
a combox etc.

There are a few sample themes distributed with SDDM.
They can be used as a starting point for new themes.

## SCREENSHOTS

![sample screenshot](https://raw.github.com/sddm/sddm/master/src/greeter/theme/maui.jpg)

## VIDEOS

* [Video background](https://www.youtube.com/watch?v=kKwz2FQcE3c)
* [Maui theme 1](https://www.youtube.com/watch?v=-0d1wkcU9DU)
* [Maui theme 2](https://www.youtube.com/watch?v=dJ28mrOeuNA)

## RESOURCES

* [Issue tracker](https://github.com/sddm/sddm/issues)
* [Wiki](https://github.com/sddm/sddm/wiki)
* [Mailing List](https://groups.google.com/group/sddm-devel)
* IRC channel `#sddm` on [chat.freenode.net](https://webchat.freenode.net?channels=sddm)

## INSTALLATION

Qt >= 5.15.0 is required to use SDDM.

SDDM runs the greeter as a system user named "sddm" whose home directory needs
to be set to `/var/lib/sddm`.

If pam and systemd are available, the greeter will go through logind
which will give it access to drm devices.

Distributions without pam and systemd will need to put the "sddm" user
into the "video" group, otherwise errors regarding GL and drm devices
might be experienced.

## VIRTUAL TERMINALS

SDDM is assumed to start at the tty specified by the cmake variable
SDDM_INITIAL_VT which is an integer and defaults to 1.

If SDDM_INITIAL_VT wasn't available, SDDM will use the next available one
instead.

You can override SDDM_INITIAL_VT if you want to have a different one if,
for example, you were planning on using tty1 for something else.

## LICENSE

Source code of SDDM is licensed under GNU GPL version 2 or later (at your choosing).
QML files are MIT licensed and images are CC BY 3.0.

## TROUBLESHOOTING

### NVIDIA Prime

Add this at the bottom of the Xsetup script:

```sh
if [ -e /sbin/prime-offload ]; then
    echo running NVIDIA Prime setup /sbin/prime-offload, you will need to manually run /sbin/prime-switch to shut down
    /sbin/prime-offload
fi
```

### No User Icon

SDDM reads user icon from either ~/.face.icon or FacesDir/username.face.icon

You need to make sure that SDDM user have permissions to read those files.
In case you don't want to allow other users to access your $HOME you can use
ACLs if your filesystem does support it.

```sh
setfacl -m u:sddm:x /home/username
setfacl -m u:sddm:r /home/username/.face.icon
```

### Custom DPI

In order to set custom DPI for high resolution screens you should configure
Xorg yourself.  An easy way is to pass an additional argument to Xorg.

Edit ``/etc/sddm.conf``, go to the ``X11`` section and change ``ServerArguments`` like this:

```
ServerArguments=-nolisten tcp -dpi 192
```

to set DPI to 192.

As an alternative you can edit Xorg configuration ``xorg.conf``, please refer to the
Xorg documentation.
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-sddm) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **Desktop** repositories:

- [SigmaOS-shell](https://github.com/AaryanSinghChauhan09/SigmaOS-shell) — Desktop shell — Quickshell/QML bar, dock, launcher, and notification center with Rust IPC bindings
- [SigmaOS-shell-config](https://github.com/AaryanSinghChauhan09/SigmaOS-shell-config) — Shell configuration CLI
- [SigmaOS-deskland](https://github.com/AaryanSinghChauhan09/SigmaOS-deskland) — Deskland — Web browser-based desktop environment clone
- [SigmaOS-hyprland-titlebars](https://github.com/AaryanSinghChauhan09/SigmaOS-hyprland-titlebars) — Hyprland titlebar/border plugin for SigmaOS — C++ plugin with SSD1306/pass-element bar rendering, pointer tools, and verify harness
- [SigmaOS-ui](https://github.com/AaryanSinghChauhan09/SigmaOS-ui) — Cross-framework UI kit for SigmaOS apps — shared design tokens resolved live from the active theme
- [SigmaOS-theme-registry](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-registry) — Theme registry & index
- [SigmaOS-theme-marketplace](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-marketplace) — Desktop/UI component for SigmaOS, inspired by Debian GNOME Tweaks.
- [SigmaOS-themes-loops](https://github.com/AaryanSinghChauhan09/SigmaOS-themes-loops) — Animated background loops for the built-in SigmaOS themes, shipped as the sigmaos-themes-loops package
- [SigmaOS-themes-intros](https://github.com/AaryanSinghChauhan09/SigmaOS-themes-intros) — **This repository is archived.**
