![Cortex](graphics/CortexLogo.svg)

> [!NOTE]
> **This is a personal project and highly experimental, use at your own risk.**
> It is the `mtlx-usd-10.8` branch of a personal fork, not an official Cortex release. It holds the
> USD and MaterialX fixes used by [Gaffer[X]](https://github.com/ilasolomon/gaffer/tree/materialx-main),
> a MaterialX-centric look-dev tool built on Gaffer. See [About this branch](#about-this-branch) below.

## About this branch ##

Based on upstream Cortex `10.8.0.0a2` (the `mtlx-usd-prs` branch for 10.7.4.2 merged into it). Every change is in `IECoreUSD`. The commits are
kept separate so that they can be offered upstream one by one; this note is its own commit, and isn't
part of any of them.

The Gaffer[X] build uses this branch's `IECoreUSD` library and Python module in place of those of the
Cortex bundled with Gaffer's dependencies.

### Credit ###

The first three features below are the work of **Alex Fuller ([boberfly](https://github.com/boberfly))**,
cherry-picked from his upstream pull requests and adapted to 10.7.4.2 (and merged into 10.8). Their commit messages say what
was adapted.

### What differs from Cortex 10.8.0.0a2 ###

**From boberfly's pull requests**

- Colour spaces on shader inputs round-trip, as an extra `<name>_colorspace` parameter
  ([#1453](https://github.com/ImageEngine/cortex/pull/1453)).
- Material prims round-trip with their bindings ([#1521](https://github.com/ImageEngine/cortex/pull/1521)) :
  Scope and Material prims keep their schema type in a `usd:schemaType` attribute, Material locations
  are put in a `__materials` set, and bindings are kept in `usd:material:binding` attributes (with
  `:full` and `:preview` for purposes). A location whose networks match its bound material binds to it,
  instead of getting a material of its own in a `cortex_autoMaterials` scope.
- GeomSubsets on meshes, with their material bindings ([#1530](https://github.com/ImageEngine/cortex/pull/1530)).
  #1530 was written without #1521, and is integrated with it here.

**Our fixes and additions**

- MaterialX shaders are written with bare ids (`ND_standard_surface_surfaceshader`, not
  `mtlx:ND_standard_surface_surfaceshader`), as other applications look them up by that name in the
  Sdr registry.
- MaterialX inputs at the default of their node definition aren't written, as MaterialX documents
  don't write them either. Writing `texcoord`, `normal` or `tangent` as zero turned a geometric
  property into a constant for other applications. Inputs with a colour space are always written.
- A colour space set as `StringData` (as from a string plug in Gaffer) is written, not only
  `InternedStringData` as reading gives.
- Material bindings are written once the whole scene has been written, so a location written before
  its material is bound to it rather than given a copy of the material.
- Bindings are written back where they were authored : bound descendants and purpose bindings no
  longer turn into new materials.
- The attribute hash of a location inside an instance includes its bound material, so instances no
  longer share the binding of whichever was read first.
- A scene with a single top-level location makes that prim the stage's default prim, so the file can
  be referenced without naming a prim.
- `.mtlx` files can be read as scenes, through USD's `usdMtlx` plugin (reading only).
- The `render:displayColor` and `render:displayOpacity` attributes read a constant one-element
  `displayColor`/`displayOpacity` primvar as a single value, and a single value is written as a
  one-element array, as the UsdGeomGprim schema requires. Before, renderers got an array they
  ignored, and writing a single value failed.


# Cortex #

Cortex is a framework for computation, rendering, and file I/O that provides a set of high-quality C++ libraries and Python modules tailored for software development in the VFX industry. This project focuses on creating a set of practical and reusable modules for technical directors, CG supervisors, and programmers, freeing them to focus on innovation and new features in their software projects.

You can find out more from our [introductory paper on Cortex](https://github.com/ImageEngine/cortex/wiki/pdfs/AnOpenSourceFrameworkForVisualEffectsSoftwareDevelopment.pdf) and the [Cortex presentations at SIGGRAPH 2011](https://vimeo.com/album/5504655).

For a proof-of-concept demonstration of Cortex’s power as a framework, see [Gaffer](https://gafferhq.org), an open-source, node-based application designed for flexible scene building, rendering, and pipeline automation.

Participation in the Cortex project requires abiding by its [Code of Conduct](CODE_OF_CONDUCT.md).


## Download ##

Download the latest source from the [releases page](https://github.com/ImageEngine/cortex/releases).


## Mailing Lists ##

- [Developer discussion](https://groups.google.com/group/cortexdev)
- [Commit notifications](https://groups.google.com/group/cortexcommits)

## Building and Testing ##

- [Prerequisites](https://github.com/ImageEngine/cortex/wiki/Building#prerequisites)
- [Building Cortex](https://github.com/ImageEngine/cortex/wiki/Building#building)
- [Testing Cortex](https://github.com/ImageEngine/cortex/wiki/Building#testing-and-documentation)


## Questions, Troubleshooting, and Feature Requests ##

If you have any questions about developing Cortex, or feature requests, please ask on the [Cortex developer group](https://groups.google.com/group/cortexdev).


## Contributions and Bugs Reports ##

Please see the project's [Contribution Guidelines](CONTRIBUTING.md).


## Copyright and License ##

© 2007–2019 Image Engine Design Inc. All rights reserved.

Distributed under the [3-Clause BSD license](LICENSE).
