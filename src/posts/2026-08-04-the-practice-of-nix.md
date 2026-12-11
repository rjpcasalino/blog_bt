---
title: The Practice of Nix
layout: post
---

Have you ever...

> sat in the rain and cried because of nix?
>
> just cried because of nix?
>
> thought why aren't more people using nix?
>
> wonder why more people aren't crying about nix in the rain?

Well, I've seen these things and I've wondered these things and I've pondered these things and what can I do? Nix is nix and so are you. It was once `*nix`, what distro? Anyhow.

To get started with nix one has to choose the right flavor of nix and the one anyone with any sense would use is [Determinate Systems](https://determinate.systems/products/nix/) flavor. It's the "validated and secure downstream distribution of NixOS/nix". All the gory details can be found [here](https://manual.determinate.systems/?phid=0192d0a6-219b-72ab-8eb8-1ced7a0e5a59). Regarding reading errors from nix, which seems to turn people away right away and I mean they'll drop it like a ton of bricks even if they're otherwise smart dudes or gals or whatever the fuck. The point is, read [this (and weep)](https://iampavel.dev/blog/how-to-read-nix-error) which states:

> The rule I learned: The error location at the top is where Nix crashed. Your bug is almost always in the last line of the trace, or just above it. Read the trace bottom-up. That's it. That's the whole trick.

**That's it. That's the whole trick**. Just read the trace bottom-up.
