<p align="center">
  <a href="https://mitrafsnap.github.io"><img src="https://img.shields.io/badge/Project%20page-mitrafsnap.github.io-cc3333" alt="Project page"></a>
  <a href="https://github.com/mitrafsnap/demo"><img src="https://img.shields.io/badge/Live%20demo-mitrafsnap%2Fdemo-cc3333" alt="Live demo"></a>
  <a href="https://github.com/mitrafsnap/evaluation"><img src="https://img.shields.io/badge/Evaluation-mitrafsnap%2Fevaluation-cc3333" alt="Evaluation"></a>
</p>

# MitraFSnap project page

Source of **[mitrafsnap.github.io](https://mitrafsnap.github.io)**, the project page for:

> **Rethinking Container Images for Large Artifacts: Fast Updates on Demand and in Place**<br>
> The paper is under review.

We keep large models in the container image and make the image updatable. An updatable image
consists of slots, components that are built independently and carry a chunk index. MitraFSnap
implements it in our builder, registry, and containerd snapshotter. A new worker starts with
the slots it selects and fetches data when it reads it. A running container switches a mounted
slot to its next version in place, without a restart. Across four language models of up to
58 GiB and a bundle of four vision models, an in-place update makes a new model version
readable 7 to 142× sooner than a replacement of the container.

## Links

| | |
|---|---|
| Project page | https://mitrafsnap.github.io |
| Builder | https://github.com/mitrafsnap/builder |
| Registry | https://github.com/mitrafsnap/registry |
| Snapshotter | https://github.com/mitrafsnap/snapshotter |
| Live demo | https://github.com/mitrafsnap/demo |
| Evaluation | https://github.com/mitrafsnap/evaluation |
| Demo videos | https://mitrafsnap.github.io/#demo |

## Live demo

The [demo](https://github.com/mitrafsnap/demo) runs one vision application with Docker,
eStargz, 2DFS, and MitraFSnap side by side and updates it in four acts. Its dashboard shows
the camera of the four methods and live charts of downtime, update latency, build time and
downloaded bytes. It runs with Docker on macOS or Linux.

```bash
git clone https://github.com/mitrafsnap/demo.git
cd demo
docker compose up -d --build    # then open http://localhost:8080
```

The [demo README](https://github.com/mitrafsnap/demo#readme) describes the scenarios, the GPU
options and how to run the registry, the builder and the backend on separate machines.

## About this repository

A static site without a build step or a framework, served by GitHub Pages from `main`.

```text
index.html                 page content, the three figures as inline SVG, theme and scroll script
assets/style.css           styles, dark and light themes, method colors as in the paper
assets/fonts/              CMU Sans Serif (SIL Open Font License, OFL.txt)
assets/video/              demo recordings (MP4) and their poster frames
.nojekyll                  tells GitHub Pages to serve the files as they are
```

**Stylesheet version.** `index.html` loads `assets/style.css?v=...`. Change the version with
every edit of the stylesheet, so browsers never combine a new page with a cached old
stylesheet.

**Preview locally**

```bash
python3 -m http.server 8000
# open http://127.0.0.1:8000
```

**Update the demo videos.** The recordings come from the demo repository.
`tools/record.py` captures the dashboard during a run, and `tools/encode.sh` writes
`demo.mp4`, `demo-highlight.mp4` and the GIF. Copy `demo.mp4` to `assets/video/traffic.mp4` or
`assets/video/people.mp4`, `demo-highlight.mp4` to `assets/video/traffic-highlight.mp4`, and
take a poster frame from the video. The numbers in the demo table come from
`tools/summary.py` applied to the trace of the same run.

**Figures.** The architecture, on-demand update, and in-place update figures are drawn as inline
SVG in `index.html` and take their colors from the theme variables in `assets/style.css`, so they
follow the dark and light themes.
