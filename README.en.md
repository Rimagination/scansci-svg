<div align="center">

<a href="https://github.com/Rimagination/scansci-svg/blob/main/assets/brand/scansci-svg-banner.svg"><img src="https://cdn.jsdelivr.net/gh/Rimagination/scansci-svg@59f10882605358a124e987622d4a594c5ced800d/assets/brand/scansci-svg-banner.png" width="100%" alt="ScanSci SVG — Editable scientific illustrations"></a>

</div>

<div align="center">

# ScanSci SVG

[简体中文](./README.md) · **English**

**Create editable scientific illustrations and botanical line drawings in SVG.** Start with a photo, sketch, existing figure or description. Name the parts you want to revise independently and receive the SVG source and a preview.

[Quick start](#quick-start) · [Photo to SVG](#photo-to-svg) · [Botanical ink](#botanical-ink) · [Asset library](https://www.scansci.com/symbols/) · [Install](#installation)

</div>

<a id="photo-to-svg"></a>

## From a sparrow photograph to editable artwork

On the left is a Eurasian tree sparrow photographed in Osaka by Laitche. The SVG on the right keeps the posture, chestnut crown, black cheek patch and folded wings. Removing the stone and background makes the bird usable in slides and ecological scenes.

| Original photograph | Reconstructed SVG preview |
| --- | --- |
| ![Eurasian tree sparrow photographed by Laitche](https://cdn.jsdelivr.net/gh/Rimagination/scansci-svg@5a3b35cdf0ec07cf45da0c0d13e722ea71f5704f/assets/examples/sparrow-photo-svg/source-photo.jpg) | ![Preview of the rebuilt tree sparrow on a white background](https://cdn.jsdelivr.net/gh/Rimagination/scansci-svg@311cd880518b5a36e089e090aca0f18bbe56bedc/assets/examples/sparrow-photo-svg/rebuilt-preview.png) |

The SVG has a transparent background. Edit the head, beak, eye, wing, tail and legs independently. The illustration simplifies feather edges and fine patterns. Some proportions differ from the photograph.

[Download SVG](assets/examples/sparrow-photo-svg/sparrow-rebuilt.svg) · [Original photo](https://commons.wikimedia.org/wiki/File:Tree_Sparrow_August_2007_Osaka_Japan.jpg) · [Case notes and credits](assets/examples/sparrow-photo-svg/README.md)

Photo by Laitche, public domain. AI-assisted SVG by ScanSci, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

<a id="quick-start"></a>

## Start with one sentence

Use an agent that can inspect images, read and write files and preview outputs. Generating a reference before reconstruction also requires image generation. If the skill is missing, send your agent this request.

```text
Install ScanSci SVG from https://github.com/Rimagination/scansci-svg
using the skill/ directory as the skill package.
```

Provide an authorized reference or start with a description.

```text
Use $scansci-svg to draw a flowering rice plant for a class.
Make the roots, stems, leaves and panicles independently editable.
```

Open the SVG and select a leaf. Check that moving it leaves unrelated structures in place. Compare the connections between organs against the preview.

For an existing scientific figure, try the following.

```text
Use $scansci-svg to rebuild this diagram as SVG. Preserve the layout, labels
and arrow directions. Keep the main objects individually editable.
```

Include the subject, intended use, features to preserve and parts you expect to edit. Species, growth stage, reference images and journal specifications can also help.

<a id="use-cases"></a>

## Examples

### Draw a study subject

Start with a plant, bird, insect, fish, microorganism, organ, habitat, instrument or engineering structure. Choose a diagram, natural illustration, botanical outline or fine ink drawing. For a specific species, compare its outline, organs and attachment points with traceable images and morphological descriptions. iNaturalist and GBIF may provide additional references.

> Draw a hoopoe using photographs and morphological descriptions. Keep the identifying features of its crest, beak and wings.

### Rebuild an existing image

Provide a photograph, illustration, screenshot or generated image. For close reproduction, focus on outlines, markings, linework and shading. For editing, specify which parts should move together. Check ambiguous features and differences with the original before accepting delivery.

> Rebuild this bird illustration in SVG. Keep the feather markings and make the wings and tail separately editable.

### Compose a scene or a figure panel

Combine objects into multi-panel figures, ecological scenes or process diagrams. For a series, keep styles consistent while varying colors or emphasis.

> Combine plants, birds and monitoring equipment in a riverside habitat diagram. Mark the sampling sites.

> Arrange these three plants as one figure. Standardize the labels and spacing and state that the panels use different scales.

### Export for a paper or presentation

Request a transparent PNG, PDF or editable PPTX and verify fonts, alignment, transparency and editability in the target application. Process animations and drawing replays are also possible. A replay reconstructs the steps from the finished figure.

> Place this figure on one editable PowerPoint slide. Keep the text and arrows adjustable.

> Move particles along the marked transport route and export a GIF.

<a id="botanical-ink"></a>

## Botanical ink illustration

Botanical ink drawings use outlines, hatching and stippling to convey leaf folds, inflorescence density, bristle direction and organ connections.

Start with species references and a morphological description. Establish the composition and pen style in a reference image, then rebuild the stems, leaves, flowers, fruits and details in SVG. Compare the result with the reference. If you already have a suitable drawing, start with reconstruction.

> Draw green foxtail from photographs and morphological descriptions. Make a detailed ink reference, then rebuild the SVG with separate leaves, sheaths, inflorescences and bristles. Omit letter labels.

### Green foxtail example

The reconstruction follows the three-stem composition. Its leaves, sheaths and inflorescences can be revised separately.

| Generated ink reference | SVG reconstruction |
| --- | --- |
| ![Generated green foxtail ink reference](https://cdn.jsdelivr.net/gh/Rimagination/scansci-svg@59f10882605358a124e987622d4a594c5ced800d/assets/examples/setaria-ink/generated-reference.png) | ![Rebuilt green foxtail preview](https://cdn.jsdelivr.net/gh/Rimagination/scansci-svg@59f10882605358a124e987622d4a594c5ced800d/assets/examples/setaria-ink/rebuilt-preview.png) |

[Download SVG](assets/examples/setaria-ink/setaria-viridis-rebuilt.svg) · [Published asset](https://www.scansci.com/api/symbols/5651aa85-74a0-48a3-a1ca-0d9bef28f711/file?download=1) · [Ink workflow](skill/references/botanical-ink-reconstruction.md)

Leaf curves and inflorescences are more regular in the reconstruction than in the reference. The simplified web version also changes some curves. Both drawings are AI-assisted and await review by a taxonomist. Morphology references include [Flora of New Zealand](https://www.nzflora.info/factsheet/taxon/Setaria-viridis.html).

See the [botanical line art guide](skill/references/botanical-line-art.md) for simpler outlines. The ink style can be retained in artwork titles and submission tags.

## Refine the same source file

> Add English and Chinese root labels.

> Make a second version that emphasizes the root system without changing the pose.

> Place both versions side by side, align titles and spacing and export a PDF for publication.

Keep the original groups as the starting point. Review labels, leader lines and connections after each revision. Name the intended application, such as Illustrator, Inkscape or PowerPoint, so checks can target that environment.

## Requirements and limits

The project recommends GPT-6 Astra. Results depend on model capabilities, reference quality and review. Verify morphology against original material before species identification, taxonomic publication or other formal scientific use. Assess editability, visual fidelity and scientific accuracy separately.

SVG source and a preview are the default deliverables. PPTX, animation and other formats depend on available tools. Check font rendering and visual details in the target application.

## Reuse and share illustrations

Browse the [ScanSci asset library](https://www.scansci.com/symbols/) for existing objects. The repository also includes plants, animals, environments, instruments and reusable scenes. Click an image to open its source.

<table>
  <tr>
    <td align="center" width="33%"><a href="https://www.scansci.com/api/symbols/4acd9b28-3028-49ee-a15f-32fc8805650f/file?download=1"><img src="https://www.scansci.com/api/symbols/4acd9b28-3028-49ee-a15f-32fc8805650f/file" height="230" alt="Hoopoe SVG"></a><br>Hoopoe</td>
    <td align="center" width="33%"><a href="https://www.scansci.com/symbols/assets/nature/plant-hemerocallis-fulva.svg"><img src="https://www.scansci.com/symbols/assets/nature/plant-hemerocallis-fulva.svg" height="230" alt="Daylily SVG"></a><br>Daylily</td>
    <td align="center" width="33%"><a href="https://www.scansci.com/api/symbols/27d1dbf9-cf20-40b6-ace1-68ad99e42909/file?download=1"><img src="https://www.scansci.com/api/symbols/27d1dbf9-cf20-40b6-ace1-68ad99e42909/file" height="230" alt="Swallowtail SVG"></a><br>Swallowtail</td>
  </tr>
</table>

[Categories](skill/references/taxonomy.md) · [Whole plants](skill/assets/plants/catalog.json) · [Nature illustrations](skill/assets/nature/catalog.json)

> Submit this ink drawing to ScanSci using the attribution and license I confirmed.

Submissions require an explicit instruction. Check the actual publication or review status returned by the site. The library is managed independently, with its own account, license and submission rules.

<a id="installation"></a>

## Installation

Use the prompt above or install the repository's `skill/` directory as `scansci-svg` in your host's skill directory. Reload the skill list.

<details>
<summary>Windows · PowerShell 7</summary>

```powershell
git clone https://github.com/Rimagination/scansci-svg.git
cd scansci-svg
$skillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
./sync.ps1 -Destination (Join-Path $skillRoot 'scansci-svg')
```

The sync script backs up an existing installation before copying updates.

</details>

<details>
<summary>macOS / Linux · Codex</summary>

```bash
git clone https://github.com/Rimagination/scansci-svg.git
cd scansci-svg
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/scansci-svg"
cp -R skill/. "${CODEX_HOME:-$HOME/.codex}/skills/scansci-svg/"
```

Back up personal changes before updating an existing installation.

</details>

## Further reading

- [SVG and format conversion](skill/references/svg-handbook.md) covers compatibility and display issues.
- [Editable text and components](skill/references/editable-workflow.md) describes reconstruction and revisions.
- [Composition](skill/references/figure-composition.md) · [Figure variants](skill/references/variation-and-learning.md)
- [Editable PPTX](skill/references/pptx-delivery.md) · [Drawing replay](skill/references/drawing-replay.md) · [Scientific animation](skill/references/scientific-animation.md)
- [Skill entry point](skill/SKILL.md) · [Evaluation notes](skill/references/evaluation.md)

## Attribution and licenses

Follow the license attached to each asset. Retain attribution for ScanSci material marked CC BY 4.0, including the green foxtail example credited to ScanSci. References, photographs and style sources retain their own rights.

The repository has no single license covering every file. Consult the individual asset records for provenance and permissions.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fscansci-svg&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fscansci-svg&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fscansci-svg&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/scansci-svg">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fscansci-svg&type=date&legend=top-left)
