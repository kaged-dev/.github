<div align="center">

<img src="https://kaged.dev/hero.svg" alt="kaged" width="100%" />

# 影 Coding in the name of

**"Fuck you, AI do what I tell you."**

*a self-hosted dashboard, daemon & DSL for operators who'd rather hold the reins than be steered around them by hidden system prompts*

[![site](https://img.shields.io/badge/kaged.dev-FFB000?labelColor=0A0A0B&label=%E5%BD%B1)](https://kaged.dev)
[![manifesto](https://img.shields.io/badge/read-the%20manifesto-FF2E63?labelColor=0A0A0B)](https://kaged.dev/manifesto.html)
[![eta](https://img.shields.io/badge/eta-soon%E2%84%A2-00E0FF?labelColor=0A0A0B)](https://kaged.dev/status.html)

</div>

---

## // 01 the problem

Every "agentic" tool ships **a leash** — for *you*.

- **opaque system prompts** you can't read, diff, or override
- **forced loops** instead of asking the operator — it gets stuck, then loops again with more confidence
- **no real sandbox** — it ran `rm -rf` on your dotfiles, sorry mate
- **cloud-only**, signed up to seven analytics vendors before you typed a prompt
- **"AI-first"**, meaning user-last

## // 02 the fix

**Agent on a leash. Not a leash on you.**

**kaged** is the operator's daemon: a project-scoped primary agent that dispatches caged subagents through a DSL *you* wrote. Cross-domain calls are explicit. Debug checkpoints are first-class. The model asks *you* — not the other way around.

- **You own the system prompts.** Read them. Edit them. Diff them.
- **Caged subagents by default** — scoped filesystem, no host network, allowlists per project.
- **Real debug checkpoints.** The model can hit pause and ask the operator. No hidden loops.
- **Your hardware, your phone, your sprawl** — mobile-first web UI, self-hosted.
- **No telemetry. No signups. No corporate.**

## // 03 the code

Everything here follows one convention: repo `kaged-<thing>` ⇔ npm `@kaged/<thing>` ⇔ image `ghcr.io/kaged-dev/kaged-<thing>`. The cage itself lands when it's ready; the pieces sharp enough to stand alone get cut loose early and published.

The whole story — manifesto, architecture, specs, ADRs, live build status — lives at [kaged.dev](https://kaged.dev). This page won't chase it.

## // eta

~~Q3 2026~~ — **soon™.** No timeline. No hype. No roadmap PDF.

---

<div align="center">

影 &nbsp;**kaged.dev** &nbsp;//&nbsp; built by ash [eventually] &nbsp;//&nbsp; *unfucked by design*

`[kaged]` · [kaged.dev](https://kaged.dev) · *sanctioned edge, sacred code*

</div>
