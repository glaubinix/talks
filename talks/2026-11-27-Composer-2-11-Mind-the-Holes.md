---
marp: true
theme: private-packagist
paginate: true
footer: ''
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: '' -->

![w:360](assets/private-packagist-logo-horizontal-2025.svg)

# Mind the Holes
## Composer Security Policies Explained

Stephan Vock &nbsp;·&nbsp; @glaubinix
2026-11-27 &nbsp;·&nbsp; packagist.com

<!--
Grüezi. I'm Swiss, so you're getting cheese.
-->

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Let's talk about cheese 🧀

---

![bg right:45% fit](assets/swiss-cheese-model.png)

# The Swiss cheese model

- Every defence layer is a slice of cheese, and every slice **has holes**
- One slice lets things through
- Stack enough slices and the holes **rarely line up**

Composer has **four built-in slices**, and you can bring your own.

<!-- _footer: 'Source: [James Reason, BMJ 2000](https://pmc.ncbi.nlm.nih.gov/articles/PMC1070929/) · [Wikipedia](https://en.wikipedia.org/wiki/Swiss_cheese_model)' -->

<!--
James Reason, Human Error (1990); the cheese-slice picture popularised in the 1990s.
Used in aviation, medicine, pandemics.
"Swiss cheese" in English = Emmentaler. Fitting.
-->

---

# Switzerland already tried a cheese policy

![bg right:40%](assets/sbrinz-route.jpg)

- **1914–1999**: the Schweizerische Käseunion, a state-backed cartel
- It bought, priced and exported the "Union cheeses": **Emmentaler, Gruyère, Sbrinz**
- Liquidated in 1999, now the market sorts it out

Composer's approach is friendlier: **sensible defaults, everything configurable.**

<!-- _footer: 'Sources: [Swiss National Museum](https://blog.nationalmuseum.ch/en/2019/11/the-cheese-collective-of-the-swiss-cheese-union/) · [swissinfo.ch](https://www.swissinfo.ch/eng/business/the-cheese-collective/47603402)' -->

---

![bg right:40%](assets/emmentaler.jpg)

# Even Emmentaler is losing its holes

- 2015, Agroscope: holes start at **tiny hay particles** in the milk
- Modern, closed milking keeps the hay out, so **fewer holes**
- 2025: a Swiss court allowed **"hole-starter" powder** in Emmentaler AOP

Holes are expected. You just need to know **where they are**.

<!-- _footer: 'Sources: [Agroscope/Empa, admin.ch 2015](https://www.admin.ch/gov/de/start/dokumentation/medienmitteilungen.msg-id-57378.html) · [Federal Administrative Court 2025](https://www.bvger.ch/en/newsroom/media-releases/enough-holes-in-emmental-cheese-1722)' -->

---

# `config.policy` at a glance

```json
"config": {
    "policy": {
        "abandoned": {}, "advisories": {}, "malware": {},
        "cooldown": {}, "my-policy": {}
    }
}
```

- **`block`**: refuse to install it during `update` / `require` / `remove`
- **`audit`**: `ignore`, `report` or `fail` in `composer audit`
- **`ignore`**: exceptions, ideally with a reason

Everything in this talk works with **Composer 2.11**.

<!--
Same shape for every policy.
-->

---

<!-- _class: lead -->

# Slice 1: Abandoned
## Tête de Moine

![bg right:40%](assets/tete-de-moine.jpg)

---

# The monks left. The cheese stayed.

![bg right:40%](assets/bellelay-abbey.jpg)

- First made by the monks of **Bellelay Abbey** (founded 1136) in the Bernese Jura
- **1797**: the French Revolution arrives, the monks are evicted
- The dairies **kept going**, and you can still buy it today

An abandoned package is the same: the original maintainers are gone.
Sometimes there's a **suggested replacement** that keeps it alive.

<!-- _footer: 'Sources: [tetedemoine.ch](https://www.tetedemoine.ch/en/infos/history) · [Wikipedia: Bellelay Abbey](https://en.wikipedia.org/wiki/Bellelay_Abbey)' -->

<!--
Technically Premonstratensian canons, "monks" is the popular wording.
-->

---

# Abandoned policy

```json
"abandoned": {
    "block": false,
    "audit": "fail",
    "ignore": {
        "bellelay/tete-de-moine": "Switching to the dairy fork next quarter."
    }
}
```

- Default: **don't block** but **fail the audit**
- It's not mouldy yet, but someone should know it's at the back of the fridge
- Want it gone for good? `"block": true`

---

# Who says it's abandoned?

Only the **maintainer**, on purpose:

- **Archiving** the GitHub repository
- Marking it **abandoned on Packagist**, optionally with a replacement
- Setting `"abandoned": true` (or `"vendor/replacement"`) in **`composer.json`**

Quiet isn't abandoned. A package nobody touched in years is **not** flagged.

---

<!-- _class: lead -->

# Slice 2: Security advisories
## Vacherin Mont-d'Or

![bg right:40%](assets/vacherin-mont-dor.jpg)

---

# When a batch goes bad

- **1983–87**: a Listeria outbreak in western Switzerland, 122 cases, ~30 deaths
- **1987**: traced to Vacherin Mont-d'Or, production and export **stopped**
- Today Swiss Vacherin Mont-d'Or AOP must be made from **heat-treated milk**

Report → block affected versions → ship a fixed release.
That's the **advisory lifecycle**. A recall names the affected batches, an advisory names the affected versions.

<!-- _footer: 'Sources: [Hansard, Dec 1987](https://api.parliament.uk/historic-hansard/written-answers/1987/dec/04/swiss-cheese) · [swissinfo.ch](https://www.swissinfo.ch/eng/life-aging/listeria-outbreak-under-control/4548976) · [Wikipedia](https://en.wikipedia.org/wiki/Vacherin_Mont-d%27Or)' -->

<!--
People died in this outbreak; tell it straight, no punchline here.
Death count varies by source (30–34), hence "~30".
-->

---

# The mould rule

![bg right:30%](assets/mouldy-cheese.jpg)

| Cheese | Mould | Severity |
|---|---|---|
| Hard cheese (Sbrinz, Gruyère) | Cut off 2.5 cm, eat the rest | `low` |
| Soft cheese (Vacherin) | Throw it out | `critical` |

```json
"advisories": {
    "ignore-severity": ["low"],
    "ignore-id": {
        "CVE-1234": "We only cook with it. Not affected."
    }
}
```

<!-- _footer: 'Source: [USDA, Molds on Food](https://www.fsis.usda.gov/sites/default/files/media_file/2021-02/Molds_on_Food.pdf)' -->

<!--
Defaults: block true, audit fail.
on-block: false → still report, don't block.
on-audit: false → still block, stop nagging.
dev-* is never blocked: nobody recalls your homemade cheese.
-->

---

# Who issues the recall?

- **GitHub Advisory Database**
- **FriendsOfPHP/security-advisories**

Recalls take time. GitHub advisory reviews are currently backed up:

- May 2026: a record **1,560** reviewed advisories, 5× the usual month
- Review time grew to **multiple weeks** for a meaningful share

The cheese might be eaten before the recall arrives.

<!-- _footer: 'Source: [GitHub blog, Inside the Advisory Database, Jun 2026](https://github.blog/security/supply-chain-security/inside-the-advisory-database-and-what-happens-when-vulnerability-volume-breaks-records/)' -->

---

<!-- _class: lead -->

# Slice 3: Malware
## Emmentaler

![bg right:40%](assets/emmentaler-wedge.jpg)

---

# Not every "Emmental" is Emmentaler

- "Emmental" is made all over the world
- Since 2011, Emmentaler AOP dairies add a secret Agroscope **bacterial culture**
- A DNA test on a few grams, even grated, tells **real from fake**

Same label, same wrapper, not the real thing inside.
That's a **compromised release**: the right package name, malicious contents.

<!-- _footer: 'Source: [House of Switzerland](https://houseofswitzerland.org/swissstories/science-education/science-safeguards-swiss-cheese)' -->

<!--
Basically a checksum for cheese.
-->

---

# Malware policy

```json
"malware": {
    "block": true,
    "block-scope": "all",
    "audit": "fail",
    "ignore-source": []
}
```

- **On by default**
- `block-scope: all` also blocks on **`composer install`**:
  if fake cheese is already in your fridge (lockfile), you still don't eat it

<!--
Swiss neutrality ends at malware.
-->

---

# Who spots the fake?

- Packagist.org imports the **Aikido** malware feed
- The Packagist.org team **manually flags** packages reported to us through other channels

Composer blocks both. `ignore-source` lets you opt out of a single source.

---

<!-- _class: lead -->

# Slice 4: Cooldown
## Gruyère

![bg right:40%](assets/gruyere-cellar.jpg)

---

# Take it out of the fridge an hour early

![bg right:40%](assets/alp-cheese-cellar.jpg)

Everyone knows cheese needs to come out of the fridge **before you eat it**.
Fresh releases are the same.

- Let others taste it first
- Gruyère AOP ages for **at least 5 months**, your dependencies only need **a day or two**
- The malicious `intercom/intercom-php` 5.0.2 was flagged within **minutes**

<!-- _footer: 'Sources: [socket.dev, Apr 2026](https://socket.dev/blog/mini-shai-hulud-packagist-malicious-intercom-php-package-compromise) · [Gruyère AOP specification](https://gruyere.com/fr/cahier-des-charges)' -->

---

# Cooldown policy

```json
"cooldown": {
    "period": "7 days"
}
```

- `"7 days"`, `"24 hours"`, `"1 week"` or seconds. Default `null` (off)
- Dev versions (e.g. `dev-main`, `2.x-dev`) are never held back
- Packages you're not updating keep their locked version

<!--
"7 days" is the example from the Composer docs, not a default or recommendation. Default is null (off).
-->

---

# Which date is on the label?

A version has **two** timestamps:

- **`time`**: the commit date, set by whoever made the release. **Attacker controlled**, easy to backdate
- **`published-time`**: when the version **appeared on Packagist**. Can't be faked by the author

Cooldown uses **`published-time`**. The cheesemaker writes the label, the shop knows when it arrived.

<!--
Repos without published-time (VCS, path, artifact) fall back to `time`.
Composer repositories must provide published-time when a cooldown is configured, or Composer errors.
-->

<!-- _footer: 'Source: [Composer docs, policy.cooldown](https://getcomposer.org/doc/06-config.md#policy)' -->

---

![bg right:35%](assets/raclette.jpg)

# Some cheese can't wait

Raclette is eaten the second it melts.

```json
"cooldown": {
    "period": "7 days",
    "ignore": {
        "our-alp/*": "We trust the cheese from our own Alp",
        "valais/raclette": "Security fixes are eaten while hot"
    }
}
```

- `ignore`: these cheeses never wait
- `--no-cooldown`: the whole platter straight from the fridge, just this once

<!--
Measured from published-time on Packagist.
COMPOSER_POLICY_COOLDOWN_PERIOD=0 to skip for one run.
-->

---

<!-- _class: lead -->

# Slice 5: Your own
## Fondue

![bg right:40%](assets/fondue.jpg)

---

# Every family has its fondue rules

- **Moitié-moitié**: half Gruyère, half Vacherin Fribourgeois
- Neuchâtel, pure Vacherin, a secret family blend...
- Drop your bread in the pot? **Forfeit.** Third time? Lake Geneva, weights on your feet

Custom policies are your **house rules**, published as a list someone maintains.

<!-- _footer: 'Sources: [fribourg.ch](https://fribourg.ch/en/la-gruyere/local-products/moitie-moitie-fondue/) · [aboutswitzerland.eda.admin.ch (incl. Asterix)](https://www.aboutswitzerland.eda.admin.ch/en/fondue-the-convivial-swiss-dish-par-excellence)' -->

---

# Custom policies

```json
"fondue-rules": {
    "block": true,
    "audit": "fail",
    "block-scope": "update",
    "sources": [
        { "type": "url", "url": "https://example.org/fondue-rules.json" }
    ],
    "ignore": { "fribourg/moitie-moitie": "Approved by grandma." }
}
```

- Composer POSTs the package names, the source returns what's off the menu
- `https://` only
- `block-scope` defaults to `update`, not `all`

<!--
Reserved names hint at what's coming: license, maintenance, support...
Private Packagist plug: centrally managed lists for the whole org.
-->

---

# Mind the holes

![bg right:30% fit](assets/swiss-cheese-model-textless.svg)

| Slice | Cheese | Default |
|---|---|---|
| Abandoned | Tête de Moine | audit fails, no block |
| Advisories | Vacherin Mont-d'Or | **block** |
| Malware | Emmentaler | **block**, even on install |
| Cooldown | Gruyère | off, turn it on! |
| Custom | Fondue | your rules |

Every slice has holes. **Stack them.**

---

# Off switches (use with care)

- `--no-cooldown`: skip only the cooldown, for this command
- `--no-blocking`: nothing is blocked, for this command. Midnight-snack mode
- `COMPOSER_POLICY=0` / `"policy": false`: no blocking **and no audit**. You'll eat anything

<!--
--no-blocking: all policy blocking off (incl. cooldown), only for that one command.
COMPOSER_POLICY=0 / "policy": false: all enforcement off on update, install AND audit;
composer audit just warns that policies are disabled and exits 0.
Env var = per run/machine, "policy": false = committed for the whole team.
-->

<!-- _footer: 'Source: [Composer CLI docs](https://getcomposer.org/doc/03-cli.md)' -->

---

# Resources & sources

**Composer docs:** [getcomposer.org/doc/06-config.md#policy](https://getcomposer.org/doc/06-config.md#policy)

<!-- TODO: QR code, links to Composer issues/PRs for cooldown -->

<div style="font-size: 0.5em; line-height: 1.4">

- Swiss cheese model: [BMJ 2000;320:768](https://pmc.ncbi.nlm.nih.gov/articles/PMC1070929/), [Wikipedia](https://en.wikipedia.org/wiki/Swiss_cheese_model)
- Käseunion: [Swiss National Museum blog](https://blog.nationalmuseum.ch/en/2019/11/the-cheese-collective-of-the-swiss-cheese-union/), [swissinfo.ch](https://www.swissinfo.ch/eng/business/the-cheese-collective/47603402)
- Emmentaler holes: [admin.ch, 28 May 2015](https://www.admin.ch/gov/de/start/dokumentation/medienmitteilungen.msg-id-57378.html), [Federal Administrative Court, B-6947/2023](https://www.bvger.ch/en/newsroom/media-releases/enough-holes-in-emmental-cheese-1722)
- Tête de Moine / Bellelay: [tetedemoine.ch](https://www.tetedemoine.ch/en/infos/history), [Wikipedia](https://en.wikipedia.org/wiki/Bellelay_Abbey)
- Vacherin Mont-d'Or outbreak: [Hansard, 4 Dec 1987](https://api.parliament.uk/historic-hansard/written-answers/1987/dec/04/swiss-cheese), [swissinfo.ch](https://www.swissinfo.ch/eng/life-aging/listeria-outbreak-under-control/4548976), [Wikipedia](https://en.wikipedia.org/wiki/Vacherin_Mont-d%27Or)
- GitHub advisory backlog: [GitHub blog, Jun 2026](https://github.blog/security/supply-chain-security/inside-the-advisory-database-and-what-happens-when-vulnerability-volume-breaks-records/)
- Mould rule: [USDA FSIS, Molds on Food](https://www.fsis.usda.gov/sites/default/files/media_file/2021-02/Molds_on_Food.pdf)
- Emmentaler fingerprint: [House of Switzerland](https://houseofswitzerland.org/swissstories/science-education/science-safeguards-swiss-cheese), [Agrarforschung Schweiz 2020](https://www.agrarforschungschweiz.ch/en/2020/01/counterfeiting-now-also-detectable-in-extra-hard-cheeses/)
- intercom-php: [socket.dev](https://socket.dev/blog/mini-shai-hulud-packagist-malicious-intercom-php-package-compromise)
- Gruyère AOP ageing: [cahier des charges](https://gruyere.com/fr/cahier-des-charges), [types of Gruyère AOP](https://gruyere.com/en/types-of-gruyere-aop)
- Fondue: [fribourg.ch](https://fribourg.ch/en/la-gruyere/local-products/moitie-moitie-fondue/), [aboutswitzerland.eda.admin.ch](https://www.aboutswitzerland.eda.admin.ch/en/fondue-the-convivial-swiss-dish-par-excellence)

</div>

---

# Image credits

<div style="font-size: 0.5em; line-height: 1.4">

- Swiss cheese model: [Davidmack](https://commons.wikimedia.org/wiki/File:Swiss_cheese_model_of_accident_causation.png), CC BY-SA 3.0
- Swiss cheese model (textless): [BenAveling](https://commons.wikimedia.org/wiki/File:Swiss_cheese_model_textless.svg), CC BY-SA 4.0
- Emmentaler: [Coyau](https://commons.wikimedia.org/wiki/File:Emmental_(fromage)_01.jpg), CC BY-SA 3.0 · [Guy Waterval](https://commons.wikimedia.org/wiki/File:Emmentaler1.JPG), CC BY-SA 4.0
- Tête de Moine: [Mr Thinktank](https://commons.wikimedia.org/wiki/File:T%C3%AAte_de_Moine.jpg), CC BY 2.0
- Bellelay Abbey: [Jérémy Toma](https://commons.wikimedia.org/wiki/File:Abbaye_de_Bellelay.jpg), CC BY-SA 4.0
- Vacherin Mont-d'Or: [Guy Waterval](https://commons.wikimedia.org/wiki/File:Vacherin_Mont_d%27OR1.JPG), CC BY-SA 4.0
- Mouldy cheese: [Creative Tools](https://commons.wikimedia.org/wiki/File:CreativeTools.se_-_PackshotCreator_-_Philadelphia_cheese_with_mold_(6002142018).jpg), CC BY 2.0
- Alp cheese cellar, Obere Bundalp: [Martin Thurnherr](https://commons.wikimedia.org/wiki/File:Obere_Bundalp_BE_K%C3%A4sekeller_01.jpg), CC BY-SA 4.0
- Gruyère cellar: [Velatrix](https://commons.wikimedia.org/wiki/File:Cave_d%27affinage_%C3%A0_Gruy%C3%A8res.JPG), CC0
- Sbrinz-Route pack horse: [Paebi](https://commons.wikimedia.org/wiki/File:Sbrinz-Route_Luzern_03.jpg), CC BY-SA 4.0
- Raclette: [Hubertl](https://commons.wikimedia.org/wiki/File:2015-01-06_Wiki_Loves_Cheese_Racletteessen_bei_WMAT_7648.jpg), CC BY-SA 4.0
- Fondue: [the_junes](https://commons.wikimedia.org/wiki/File:Cheese_fondue-01.jpg), CC BY 2.0

All images via Wikimedia Commons, resized.

</div>

---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# Thank you

Stephan Vock &nbsp;·&nbsp; @glaubinix &nbsp;·&nbsp; packagist.com
