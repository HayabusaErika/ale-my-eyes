# Ale, My Eyes!

Ale, My Eyes!（AME）是开源的非营利辅助软件，借助无障碍接口和人工智能，帮助视障与肢体障碍的人使用电脑。

Ale, My Eyes! (AME) is open-source nonprofit assistive software. It uses accessibility APIs and AI to help people with visual or physical disabilities use a computer.

This repository is the project entry point. Desktop and mobile source left this tree in July 2026. The headless service lives in its own repository. Each component owns its runtime and its own copy of the shared library. Cargo dependencies stay inside that repository. Build, test, and contribution instructions are in the repository you are changing.

## Components

### [Desktop and CLI](https://github.com/Risaly-Noroki-Dev-Club/ale-my-eyes-desktop)

Rust and Slint application for the computer: voice, screen understanding, and confirmed actions. Workspace crates are `ale-core`, `ale-gui`, `ale-cli`, and `ale-modeld`.

Start from that repository's README.

### [Android companion](https://github.com/Risaly-Noroki-Dev-Club/ale-my-eyes-mobile)

Android app that collects voice on the phone and sends it to the computer over the local network. Model inference stays off the phone. Workspace crates are `ale-core` and `ale-gui`.

Start from that repository's README. Architecture and the remote protocol are in its `docs/` directory.

### [Headless server](https://github.com/Risaly-Noroki-Dev-Club/ale-server)

Service for the computer being used: an HTTP API, an encrypted device channel, screen capture, and guarded automation. It runs on Debian arm64, including Raspberry Pi.

Start from that repository's README. The maintained documents are:

- [HTTP API](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/API.md)
- [Deployment](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/DEPLOY.md)
- [Architecture](https://github.com/Risaly-Noroki-Dev-Club/ale-server/blob/master/docs/ARCHITECTURE.md)

`master` is the default branch of `ale-server`.

## Documentation

[docs/README.md](docs/README.md) lists where the current documents live. The other pages in this repository are pointers to those documents.

## Contributing

File issues and pull requests on the component repository that owns the change. Changes to this entry point — the landing page and the pointers in `docs/` — belong here.

## License

MIT. See [LICENSE](LICENSE).
