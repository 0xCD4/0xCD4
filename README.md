<a href="https://en.csintresearch.org/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
    <img src="assets/header-light.png" width="100%" alt="The opening of csintresearch.org. On the left are the CSINT logo, the name Ahmet Göker, the line Open-source researcher and threat analyst, and the sentence I follow a claim back to the record it rests on. A hand-drawn line leads from that sentence to a taped sheet on the right. The sheet is a Verisign RDAP record with two marked lines, the capture time and the registration time 2017-05-12T15:08:04Z.">
  </picture>
</a>

<sub><b>1</b> The record was taken from Verisign's .com RDAP service on 8 September 2026 and kept as a file. <b>2</b> The WannaCry sample examined in the article stopped if this domain answered. The domain was registered on 12 May 2017 at 15.08 UTC, and the sample stopped spreading. Read <a href="https://en.csintresearch.org/research/wannacry-kill-switch">the story behind this record</a> or open <a href="https://en.csintresearch.org/haber/evidence/wannacry-registration.txt">the raw record</a>.</sub>

Hi, I'm **Ahmet Göker**. I run [CSINT Research](https://en.csintresearch.org/) on my own.

Most of what I do is digging into real events, files and odd software behaviour with public records, then writing it up so you can check every step yourself. On the side I build small defensive tools and practice labs, mainly for OSINT and for reviewing AI automation workflows.

The site is in [English](https://en.csintresearch.org/) and [Türkçe](https://csintresearch.org/). I'm also on [LinkedIn](https://www.linkedin.com/in/ahmet-g%C3%B6ker), [X](https://x.com/_shadowintel_) and [YouTube](https://www.youtube.com/@shadowintel_).

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-working-on-dark.png"><img src="assets/h-working-on-light.png" height="46" alt="What I'm working on"></picture></h2>

<a href="https://github.com/0xCD4/N4TIVE"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/n4tive-dark.png"><img align="right" width="44%" src="assets/n4tive-light.png" alt="Three screens of the N4TIVE app. The home screen lists eight challenges, the second screen shows the Ghost Export challenge, and the third shows the seven checks of the Anti-Debug Gauntlet with one of them failing."></picture></a>

### [N4TIVE](https://github.com/0xCD4/N4TIVE)

Eight reverse engineering challenges inside the native libraries of an Android app. Each one is a small C library that keeps a flag away from you. The first hides it under three layers of encryption. Further on there is a custom virtual machine and a check that runs inside signal handlers.

The [latest release](https://github.com/0xCD4/N4TIVE/releases/latest) holds two prebuilt APKs, one that keeps its symbols and one that is stripped. Both were run on an Android 15 emulator. Neither has been tried on ARM hardware.

<br clear="right">

### [n8n AI Agent Security Lab](https://github.com/0xCD4/n8n-ai-agent-security-lab)

An n8n AI workflow can turn risky between two releases without anyone noticing. The scanner reads an exported workflow on your machine, never runs it, and shows where outside input reaches a model or where a model can write somewhere without anyone approving it.

There's a pull-request check for GitHub, a [sample review](https://github.com/0xCD4/n8n-ai-agent-security-lab/blob/main/reports/sample-security-review.pdf), and a [scan of the 100 most-viewed public AI Agent templates](https://github.com/0xCD4/n8n-ai-agent-security-lab/blob/main/research/template-study/top-100/summary.md). The scan report also says what it can't tell you.

### [GOSI-ready OSINT VM](https://github.com/0xCD4/gosi-ready-osint-vm)

A shared VM image can quietly carry someone's cookies, keys and shell history. So this one is a setup script you can read before running it on a clean Ubuntu 24.04 machine. It also sets up case folders and templates for the boring but important parts, the evidence log, source reliability, the timeline and the final report.

Grab the [latest release](https://github.com/0xCD4/gosi-ready-osint-vm/releases/latest), or read the [project page](https://en.csintresearch.org/gosi-ready-osint-vm) first. I made it while studying GIAC GOSI material. It isn't a certification and it isn't affiliated with GIAC.

### [TraceFlow](https://github.com/0xCD4/traceflow-thesis)

My undergraduate thesis at Erciyes University, finished in October 2025. I looked at what a small DynamoRIO client really records while a Linux binary runs, wrote down where my prototype fell short, and sketched a thread-aware version. The [full PDF](https://github.com/0xCD4/traceflow-thesis/blob/main/TraceFlow_Thesis.pdf) is in the repo.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-selected-work-dark.png"><img src="assets/h-selected-work-light.png" height="46" alt="Selected work"></picture></h2>

One examination from each field I work in. The rest is in the [research archive](https://en.csintresearch.org/research), which is also in [Türkçe](https://csintresearch.org/arastirmalar).

<a href="https://en.csintresearch.org/research/tl-wr841n-firmware-part-3"><img align="right" width="28%" src="assets/work-router.png" alt="Console output. A strings command lists the command patterns inside libcmm.so, among them dropbear, dhcpd and upnpd."></a>

**Reverse engineering**, 25 November 2026

### [A router's start-up chain and the programs that could wait for requests from the network](https://en.csintresearch.org/research/tl-wr841n-firmware-part-3)

In a router firmware image the start-up script starts a single program, and the command patterns of the services sit in a library. Also in [Türkçe](https://csintresearch.org/arastirmalar/tl-wr841n-firmware-bolum-3).

<br clear="right">

<a href="https://en.csintresearch.org/research/cropped-photo-exif"><img align="right" width="28%" src="assets/work-cropped-photo.webp" alt="The small thumbnail read from a cropped file. It still shows the whole test image, colour bars on the left and a red field with the number 0451 on the right."></a>

**Digital traces**, 12 November 2026

### [The photo was cropped, the cut part stayed in the file](https://en.csintresearch.org/research/cropped-photo-exif)

In five of fifteen crop conditions, on both computers, the file went on carrying the small thumbnail that shows the photo as it was before the crop. Also in [Türkçe](https://csintresearch.org/arastirmalar/kirpilan-fotograf-exif).

<br clear="right">

<a href="https://en.csintresearch.org/library/comment-catalogue-record"><img align="right" width="15%" src="assets/work-comment-catalogue.jpg" alt="Cover of the booklet Comment, Catalogue, Record."></a>

**Threat intelligence**, 3 November 2026

### [Comment, Catalogue, Record](https://en.csintresearch.org/library/comment-catalogue-record)

Tracing a DonutSMP cheat video through public records, from a download link in a YouTube comment to a mod catalogue and published hash records. A booklet of 32 pages, free in full. Also in [Türkçe](https://csintresearch.org/kutuphane/yorum-katalog-kayit).

<br clear="right">

<a href="https://en.csintresearch.org/osint-analysis/angora-parliament-photo"><img align="right" width="28%" src="assets/work-angora.jpg" alt="A glass negative from the Bain collection of the Library of Congress. A building with a tiled roof and a flag stands beside an unpaved road. The plate is labelled Parliament B'ld'g, Angora."></a>

**OSINT / Visual verification**, 1 October 2026

### [A photo labelled 1915: the archive gave another range](https://en.csintresearch.org/osint-analysis/angora-parliament-photo)

Do the archive, building and shadows support the 1915 label on this Parliament photograph? Also in [Türkçe](https://csintresearch.org/osint-analizi/angora-parliament-photo).

<br clear="right">

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/h-more-labs-dark.png"><img src="assets/h-more-labs-light.png" height="46" alt="More labs"></picture></h2>

- **[Linux Kernel Exploitation CTF Lab](https://github.com/0xCD4/kernel-ctf-lab)**<br>Five buggy kernel modules in QEMU, with mitigations turned on one at a time.
- **[Kernel-Linux](https://github.com/0xCD4/Kernel-Linux)**<br>Eight small steps into the kernel, each tested in QEMU on six kernel releases.
- **[Operation Glass Harbor](https://github.com/0xCD4/operation-glass-harbor)**<br>A made-up incident to investigate. All the people, domains and logs in it are fake.
- **[OWASP LLM Security Lab](https://github.com/0xCD4/OWASPLLMsecurity)**, in Turkish<br>One lab per item of the OWASP Top 10 for LLM Applications 2025. It runs locally with a built-in simulator, so you don't need an API key.
- **[RAGPoison Lab](https://github.com/0xCD4/RAGPoison-Lab)**, in Turkish<br>Try to slip a poisoned document into a chatbot's knowledge base.
- **[WhenFree](https://github.com/0xCD4/WhenFree)**<br>Nothing to do with security. A little Windows tool that finishes a delete, move or rename once the file is no longer locked.

Older reverse-engineering experiments are still in the repositories tab.
