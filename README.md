<a href="https://ghostlink.software"><img alt="GhostLink. Every app. None of your wallet. Private access layer for Solana, open source." src="assets/banner.png" width="100%"></a>

<p align="center">
  <a href="https://ghostlink.software"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/ghostlink-laboratories/ghostlink"><b>Code</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/ghostlink-laboratories/ghostlink#quickstart"><b>Quickstart</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/ghostlink-laboratories/ghostlink/discussions"><b>Discussions</b></a> &nbsp;·&nbsp;
  <a href="https://x.com/Ghostlink_labs"><b>X</b></a> &nbsp;·&nbsp;
  <a href="https://t.me/ghostlink_labs"><b>Telegram</b></a>
</p>

GhostLink is an open-source kit for Solana. It lets people use apps and bots without showing their wallet or handing over its key.

| Private sign-in | Pockets for bots |
| :-- | :-- |
| Prove "I hold at least 100 of this token" without sending your wallet address or your exact balance. | Give a bot a budget instead of your key. You set the daily limit, the tokens and the end time. |
| Each site gets its own ID for you, so sites cannot match you up by that ID. | The bot cannot withdraw or raise its own limits. You can stop it at any time. |

### Try it

You need Node 22.16 or newer, or Node 24. This checks a real zero-knowledge login proof on your own machine.

```bash
git clone https://github.com/ghostlink-laboratories/ghostlink.git
cd ghostlink
corepack enable
pnpm install --frozen-lockfile
pnpm -r build
pnpm --filter @ghostlink/example-verify-login start
```

### Build with us

- **Read:** [how to contribute](https://github.com/ghostlink-laboratories/ghostlink/blob/main/CONTRIBUTING.md)
- **Ask or share an idea:** [Discussions](https://github.com/ghostlink-laboratories/ghostlink/discussions)
- **Found a security problem?** Report it [privately](https://github.com/ghostlink-laboratories/ghostlink/security/policy), please

> **Experimental.** GhostLink runs on local and test networks only. It has had no outside security audit and uses development proving keys, so do not use it with real funds.
