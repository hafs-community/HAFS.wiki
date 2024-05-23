# Welcome to the HAFS wiki!

_\*This wiki is a work in progress; more information will be added as time allows.\*_

This repository contains the source code and supporting files for the Hurricane Analysis and Forecast System (HAFS), which is the Unified Forecast System (UFS) Hurricane Application. HAFS is the [FV3](https://hafs.readthedocs.io/en/develop/Reference/Glossary.html#term-FV3)-based multi-scale model and data assimilation system capable of providing tropical cyclone (TC) analyses and forecasts of the inner core structure of TCs (including hurricanes and typhoons). HAFS capabilities are key to improving size and intensity predictions, as well as predictions of the large-scale environment that is known to influence a TC’s motion. HAFS development targets an operational analysis and forecast system for hurricane forecasters with reliable, robust, and skillful guidance on TC track and intensity (including rapid intensification), storm size, genesis, storm surge, rainfall, and tornadoes associated with TCs. 

This wiki includes a [Getting Started](https://github.com/hafs-community/HAFS/wiki/Getting-Started) section with recommendations for new users. It also includes information on [documentation and user support](#documentation-and-user-support) and [information for developers](#developer-information) on code contributions to HAFS. 

## Contact Us 
User Support: Gillian Petro and Joshua Kublnick (post questions under [Discussions](https://github.com/hafs-community/HAFS/discussions) or email [support.epic@noaa.gov](mailto:support.epic@noaa.gov)).

## Getting Started

Please see the [Getting Started](https://github.com/hafs-community/HAFS/wiki/Getting-Started) page for information on supported platforms, and visit the [User's Guide Quick Start](https://hafs.readthedocs.io/en/latest/BuildingRunningTesting/QuickStart.html) chapter for instructions on running HAFS.

## Documentation and User Support

| Resource | Description |
| :---    | :--- |
| [HAFS User's Guide](https://hafs.readthedocs.io/en/develop/) | User's Guide for the `develop` branch. This may have gaps and errors. |
| Scientific Documentation (forthcoming) | In-code documentation for scientists and developers |
| [GitHub Discussions](https://github.com/hafs-community/HAFS/discussions/categories/q-a) (support forthcoming) | Q & A Forum for HAFS-related questions |

## Developer Information

HAFS aims to provide an advanced analysis and forecast system for cutting-edge research on modeling, physics, data assimilation, and coupling to earth system components for high-resolution TC predictions. Currently, HAFS is under active development with collaborative efforts among NCEP/EMC, AOML, GFDL, GSL, ESRL/NESII, OFCM/AOC, DTC, NCAR, and the broader research community.

The [Contributor’s Guide](https://hafs.readthedocs.io/en/develop/ContributorsGuide/index.html) provides information on contribution standards and processes for developers interested in contributing to HAFS. Among other topics, it includes:
- A chapter on [forking the HAFS repository](https://hafs.readthedocs.io/en/develop/ContributorsGuide/GitHubBasicSteps.html#fork-the-hafs-repository-and-clone-the-forked-repository-locally)
- A chapter on [creating a Feature Branch](https://hafs.readthedocs.io/en/develop/ContributorsGuide/GitHubBasicSteps.html#create-a-feature-branch-from-the-develop-branch)

## Release Tags
See the [HAFS v2.0.0 (Major) release notes](https://github.com/hafs-community/HAFS/blob/production/hafs.v2/docs/Release_Notes.hafs.v2.0.0.md) for information on the upcoming operational HAFS release, which will take place on or around July 1, 2024. It corresponds to the [production/hafs.v2](https://github.com/hafs-community/HAFS/tree/production/hafs.v2) branch. See the [Tags](https://github.com/hafs-community/HAFS/tags) page for more information on the tags associated with recent/planned releases. Currently, community support for releases is limited, but users are welcome to adapt the release code for use in their research. 