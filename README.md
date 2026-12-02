About gaiaxpy-feedstock
=======================

Feedstock license: [BSD-3-Clause](https://github.com/conda-forge/gaiaxpy-feedstock/blob/main/LICENSE.txt)

Home: https://gaia-dpci.github.io/GaiaXPy-website/

Package license: BSD-3-Clause

Summary: GaiaXPy is a Python library to facilitate handling Gaia BP/RP spectra as distributed from the Gaia archive.

# GaiaXPy

GaiaXPy is a Python package for working with Gaia BP/RP (XP) spectra. It supports  DR3 and DR4 mean spectra and
provides tools for simulating DR4 XP coefficients and modelling DR4 epoch spectra.

| Task                                                                                   | GaiaXPy tools | Gaia releases |
|----------------------------------------------------------------------------------------| --- | --- |
| Sample continuous XP coefficients in pseudo-wavelength                                 | `convert` | DR3, DR4 |
| Reconstruct a flux spectrum on a wavelength grid in nm                                 | `calibrate` | DR3, DR4 |
| Compute synthetic photometry with magnitudes, fluxes and flux errors                   | `generate` | DR3, DR4 |
| Correct synthetic photometry flux errors where correction tables are available         | `generate` with `error_correction=True`, or `apply_error_correction` for existing photometry | DR3, DR4 |
| Simulate XP coefficients from spectra sampled in wavelength                            | `simulate` | DR4 |
| Load epoch spectra and build the matrices for predicting flux samples for each transit | `load_epoch_spectra`, `evaluate_aij`, `evaluate_design` | DR4 |

## Installation

To install the public release from PyPI:

```sh
pip install GaiaXPy
```

For a development or pre-release version, see the
[installation guide](https://gaiaxpy.readthedocs.io/en/latest/installation.html).

## Documentation and tutorials

- [GaiaXPy homepage and tutorials](https://gaia-dpci.github.io/GaiaXPy-website/)
- [GaiaXPy documentation](https://gaiaxpy.readthedocs.io/en/latest/)
- [Gaia Archive](https://archives.esac.esa.int/gaia/)

## Questions and feedback

For questions, bug reports or feature requests, use the
[GitHub issue tracker](https://github.com/gaia-dpci/GaiaXPy/issues). Bug reports
should include the GaiaXPy and Python versions, the function call, the complete
error message and a small example that reproduces the issue.

## Citation

Cite the DOI for the GaiaXPy version used in the analysis. See the
[citation guide](https://gaiaxpy.readthedocs.io/en/latest/cite.html) for
version-specific DOIs and references.

## Licence

[BSD 3-Clause](LICENCE).


Current build status
====================


<table><tr>
    <td>All platforms:</td>
    <td>
      <a href="https://github.com/conda-forge/gaiaxpy-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/conda-forge/gaiaxpy-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-gaiaxpy-green.svg)](https://anaconda.org/conda-forge/gaiaxpy) | [![Conda Downloads](https://img.shields.io/conda/dn/conda-forge/gaiaxpy.svg)](https://anaconda.org/conda-forge/gaiaxpy) | [![Conda Version](https://img.shields.io/conda/vn/conda-forge/gaiaxpy.svg)](https://anaconda.org/conda-forge/gaiaxpy) | [![Conda Platforms](https://img.shields.io/conda/pn/conda-forge/gaiaxpy.svg)](https://anaconda.org/conda-forge/gaiaxpy) |

Installing gaiaxpy
==================

Installing `gaiaxpy` from the `conda-forge` channel can be achieved by adding `conda-forge` to your channels with:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install gaiaxpy
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install gaiaxpy
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add gaiaxpy
# for installing globally
pixi global install gaiaxpy
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `gaiaxpy` available on your platform:

<details>
<summary>With conda</summary>

```
conda search gaiaxpy --channel conda-forge
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search gaiaxpy --channel conda-forge
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search gaiaxpy --channel conda-forge
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search gaiaxpy --channel conda-forge

# List packages depending on `gaiaxpy`:
mamba repoquery whoneeds gaiaxpy --channel conda-forge

# List dependencies of `gaiaxpy`:
mamba repoquery depends gaiaxpy --channel conda-forge
```

</details>



About conda-forge
=================

[![Powered by
NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A)](https://numfocus.org)

conda-forge is a community-led conda channel of installable packages.
In order to provide high-quality builds, the process has been automated into the
conda-forge GitHub organization. The conda-forge organization contains one repository
for each of the installable packages. Such a repository is known as a *feedstock*.

A feedstock is made up of a conda recipe (the instructions on what and how to build
the package) and the necessary configurations for automatic building using freely
available continuous integration services. Thanks to the awesome service provided by
[Azure](https://azure.microsoft.com/en-us/services/devops/) and [GitHub](https://github.com/)
it is possible to build and upload installable packages to the
[conda-forge](https://anaconda.org/conda-forge) [anaconda.org](https://anaconda.org/)
channel for Linux, Windows and OSX respectively.

To manage the continuous integration and simplify feedstock maintenance,
[conda-smithy](https://github.com/conda-forge/conda-smithy) has been developed.
Using the ``conda-forge.yml`` within this repository, it is possible to re-render all of
this feedstock's supporting files (e.g. the CI configuration files) with ``conda smithy rerender``.

For more information, please check the [conda-forge documentation](https://conda-forge.org/docs/).

Terminology
===========

**feedstock** - the conda recipe (raw material), supporting scripts and CI configuration.

**conda-smithy** - the tool which helps orchestrate the feedstock.
                   Its primary use is in the construction of the CI ``.yml`` files
                   and simplify the management of *many* feedstocks.

**conda-forge** - the place where the feedstock and smithy live and work to
                  produce the finished article (built conda distributions)


Updating gaiaxpy-feedstock
==========================

If you would like to improve the gaiaxpy recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`conda-forge` channel, whereupon the built conda packages will be available for
everybody to install and use from the `conda-forge` channel.
Note that all branches in the conda-forge/gaiaxpy-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@cgobat](https://github.com/cgobat/)
* [@druzm](https://github.com/druzm/)
* [@fdeangeli](https://github.com/fdeangeli/)
* [@mwittgen](https://github.com/mwittgen/)
* [@roceb](https://github.com/roceb/)

