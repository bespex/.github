# be spex

**Small, focused apps for Linux – free and open source.**

Desktop tools that open in an instant, do one thing well and stay out of your way.

**Website:** https://be-spex.github.io

| App | What it is | |
| --- | --- | --- |
| [Tusq](https://be-spex.github.io/tusq/) | TSX/JSX viewer | Shows a React component straight from its file – no Node.js, no project, no dev server |
| [Marq](https://be-spex.github.io/marq/) | Markdown viewer | Markdown files, rendered – just to read |
| [Jayq](https://be-spex.github.io/jayq/) | JSON viewer | JSON as a foldable tree, with jq filters built in |
| [Xaq](https://be-spex.github.io/xaq/) | XML viewer | XML indented, coloured and foldable, with an XSLT view |
| [Maillet](https://be-spex.github.io/maillet/) | Mail in your tray | New mail at a glance, mails as tasks, one-time passwords ready to copy |
| [PocketTray](https://be-spex.github.io/pockettray/) | Collapse your tray | A Cinnamon system tray with a pocket for the icons you rarely need |

Tusq, Marq, Jayq and Xaq are the [Qiew](https://github.com/be-spex/Qiew) quick viewers: one small, read-only viewer per file type.

## Install

On Debian, Ubuntu and Linux Mint, from the signed [package repository](https://be-spex.github.io/packages/):

```sh
curl -fsSLO https://be-spex.github.io/packages/be-spex-archive-keyring.deb
sudo apt install ./be-spex-archive-keyring.deb && sudo apt update
sudo apt install tusq marq jayq xaq maillet pockettray   # any of them
```

Most apps are also available as an AppImage from their releases.
