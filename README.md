# pedicure-bin

An `R` package for pedigree tables, and pedigree and marker derived relationship
matrices. Some methods include:

- Compute the numerator relationship matrix and its inverse directly from
  pedigree records
- Form the realised relationship matrix from genetic marker scores
- Impute missing values in marker matrices

# Installation

Compiled `pedicure` packages for

- macOS (Apple Silicon),
- macOS (Intel),
- Linux (x86_64), and
- Windows (x86_64)

systems are
under the [releases](https://github.com/mmaedhub/pedicure-bin/releases) tab.
homepage.

For macOS on Apple Silicon (for example) install from the system command line with

```shellscript
> R CMD INSTALL pedicure_3.2.0_Darwin_arm64.tgz
```

or at the `R` console using

```R
> install.packages("pedicure_3.2.0_Darwin_arm64.tgz", repos = NULL)
```

or interactively from within `R-gui`, `Rstudio` or `R.app`.

## Dependencies

Installing an `R` package from a local binary file will not automatically resolve or download
missing dependencies.

`pedicure` depends on

- Matrix,
- methods,
- utils,
- Rdpack

and _suggests_

- dwrPlus
