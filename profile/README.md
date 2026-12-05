<p align="center">
  <a href="https://tenir.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/tenir-banner-dark.png">
      <img src="./assets/tenir-banner-light.png" alt="Tenir. You build AI. Tenir operates it." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  Tenir builds, runs and maintains an open AI platform on your own Kubernetes cluster,<br>
  within the authority your teams define.
</p>

<p align="center">
  <a href="https://github.com/tenir-dev/tenir"><b>Source</b></a>
  &nbsp;·&nbsp;
  <a href="https://tenir.dev"><b>Website</b></a>
  &nbsp;·&nbsp;
  <a href="https://tenir.dev/#in-action"><b>Watch the films</b></a>
  &nbsp;·&nbsp;
  <a href="https://tenir.dev/#contact"><b>Request early access</b></a>
</p>

---

### How it works

You point Tenir at the container image that holds your agent. Tenir proposes what it will keep true. You accept, and Tenir builds and keeps the rest, one reviewed pull request at a time.

```bash
tenir declare ghcr.io/acme/notes-agent:1.0 --team growth
```

1. **Declare.** The AI crew says what runs, and what working means.
2. **Authorize.** Ops write the charter: what Tenir may do alone, must ask about, or must never do.
3. **Keep.** Tenir checks every run, repairs what it may, and asks the crew that owns the rest.

### Safe to let in

- **Every change is a pull request.** A required check in your own CI judges each one against your charter.
- **Code decides and applies.** The model only drafts.
- **Your platform stays yours.** Remove Tenir, and the keeping stops, not the work.

### Built on open components

Kubernetes · Argo CD · Agent Substrate · gVisor · AX

### Where it stands

Tenir is open source under Apache-2.0, and in alpha. The code, the documentation and the releases are in [tenir-dev/tenir](https://github.com/tenir-dev/tenir).

Running AI agents on Kubernetes? **[Request early access](https://tenir.dev/#contact).**

---

<p align="center">
  <sub><i>Tenir</i> is French: to hold, to keep. As in <i>tenir une promesse</i>, to keep a promise.</sub>
</p>
