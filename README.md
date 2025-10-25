## Introduction

Port of `murphy` Vim built-in theme into TextMate syntax. Perfect for tools such as `bat` previewer.

### Installation

1. Put the `theme/murphy.tmTheme` into the [bat][bat] configuration directory _(you can check where it is by running `echo "$(bat --config-dir)/themes/"`)_.
2. Rebuild the cache `bat cache --build`.
3. Done

## Acknowledgements

Original author of the Murphy theme - Ron Aaron <ron@ronware.org>.
This repository is just a port.

[bat]: https://github.com/sharkdp/bat
