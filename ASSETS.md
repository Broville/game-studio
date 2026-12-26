# Reusable asset pipeline

## Source first, create second
Use original work, authorized reusable assets and properly licensed source material. Look for an existing prop before procedurally modeling every crate or chair. Keep custom art for signature characters, creatures, silhouettes and major story objects. A high triangle count alone does not make an asset visually convincing.

Three useful output paths from an editable master:
- **Sprite stacks:** slice or bake at game scale for dense crowds or intentional pixel-inspired presentation; measure texture memory, overdraw and animation cost.
- **Real-time meshes:** GLB/glTF or native engine format, simplified geometry, textures and LODs as justified; use for steering, rotation, authored animation and variable camera angles.
- **Pre-rendered sprites:** bake views/frames from a high-detail master when the camera and animation set are bounded. Compare atlas size and detail.

## External asset intake
[NVIDIA SimReady Assets](https://huggingface.co/datasets/nvidia/simready-assets) is a candidate source for industrial fixtures and everyday props. As reviewed 2026-12-26, its dataset card reported 3,285 OpenUSD assets, 506 GB and CC BY 4.0. It is simulation-oriented rather than a browser-ready game pack. A crate package reviewed was about 75 MB, a brake lathe about 1.4 GB. Do not mirror the full dataset. Verify current package-specific licenses, dependencies, creator credit, textures and intended distribution before use. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) permits commercial reuse and adaptation when its conditions are met, including attribution, license reference and marking modifications. Other rights can still apply.

Candidate workflow:
1. Select by category, dimensions, visual fit, license and actual package size. Pin revision; fetch only the selected asset and required dependencies into an isolated cache.
2. Import to the chosen authoring environment; confirm orientation, scale, textures and material fidelity. A USD material or physics definition may need translation rather than importing directly.
3. Simplify or bake without breaking silhouette, named attachments, rigs or required material details. Export target-specific GLB, engine asset or sprite atlas.
4. Compare identical views and actual gameplay scale. Measure transfer bytes, decoded texture memory, load time and frame pacing on target hardware. Reject visually unsuitable or oversized conversions.
5. Record the manifest and preserve attribution in shipped credits. Keep original sources outside shipped public output; avoid accidental redistribution of unnecessary dependencies or private files.

## Asset manifest (one entry per source)
- Asset ID and title / creator and attribution text
- Original URL, pinned source revision, download date and checksum
- License link and package-specific notices; modifications and additional rights checks
- Editable source location and selected output format / export settings
- Size, target engine and observed performance / visual grade
- Approved usage scope, revision and credits entry

Do not assume that a platform's asset-library label applies to every bundled component. If rights or compatibility are unresolved, keep the asset out of releases.
