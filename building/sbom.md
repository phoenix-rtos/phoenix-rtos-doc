# Software Bill of Materials

The build system can generate a Software Bill of Materials (SBOM) of the system
image in the [CycloneDX][cyclonedx] format in version 1.6 ([JSON
reference][cyclonedx-1.6]).

This page explains how to generate the SBOM, how to describe the components so
that they are reported correctly, and how to interpret the Phoenix-RTOS specific
fields of the result.

## Prerequisites

If [building using Docker](linux.md#building-using-docker), no extra steps are
needed.

Otherwise, in addition to the [build dependencies](linux.md), install the Python
requirements of `phoenix-rtos-build`. We recommend installing them in a virtual
environment in the `phoenix-rtos-project` directory:

```{shell-transcript}
[user] python3 -m venv _venv
[user] source _venv/bin/activate
[user] pip install -r phoenix-rtos-build/requirements.txt
```

Activate the virtual environment before running `build.sh`.

## Generate the SBOM

Every component built with the `phoenix-rtos-build` Makefiles and every
installed port emits an SBOM fragment during the build. The `sbom` step of
`build.sh` collects the fragments, matches them against the files in the built
image and writes the final image SBOM.

1. Build the image, including the `image` step:

   ```{shell-transcript}
   [user] TARGET=armv7a7-imx6ull-evk phoenix-rtos-build/build.sh all
   ```

2. Generate the SBOM:

   ```{shell-transcript}
   [user] TARGET=armv7a7-imx6ull-evk phoenix-rtos-build/build.sh sbom
   ```

   You can also run both steps at once, for example `build.sh all sbom`.

The SBOM is written to `_boot/<TARGET>/phoenix.cdx.json`.

```{note}
The `sbom` step fails if the root filesystem changed after the image was built.
Rebuild the image before generating the SBOM.
```

### Configure the SBOM

To configure the SBOM, set the following variables in the environment or export
them from `build.project`:

`SBOM_SCOPE` (optional)
: Component inclusion scope. Set to `image` (default and recommended) to include
  only the components found in the image and the components statically linked
  into them. Set to `build` to include all components built.

`SBOM_PRODUCT` (optional)
: Product name, recorded in the `phoenix:product` property.

`SBOM_VERSION_FILE` (optional)
: Path of a file in the root filesystem, for example `/etc/version`. Its first
  line is used as the firmware version. By default, the firmware version is the
  Phoenix-RTOS version.

`SBOM_IMAGE_FILES` (optional)
: Space-separated list of files in `_boot/<TARGET>` that make up the image. By
  default, all files in `_boot/<TARGET>` are used, except host utilities and
  generated SBOMs.

The vendor name, the license of the firmware image and the PURL namespace used
for first-party components are defined in `phoenix-rtos-build/build.env`.

## Describe your components

### Makefile components

Components built with `binary.mk` or `static-lib.mk` are added to the SBOM
automatically.

The license of a repository's own code is set once, in the top-level `Makefile`
of the repository, after including `Makefile.common`:

```make
REPO_LICENSE := BSD-3-Clause
```

The `REPO_LICENSE` is inherited by each component. If neither `REPO_LICENSE` nor
`LICENSE` is set, no license is recorded for the component and a warning is
printed.

```{note}
Don't include the licenses of code vendored in `LOCAL_SBOM`, because they are
added from the vendored SBOM.
```

To provide other metadata of a component, set the following variables before
including the Makefile:

`LICENSE` (optional)
: License of the component's own code, if it differs from `REPO_LICENSE`, as an
  [SPDX license expression][spdx-expr]. Set to `NONE` if all code of the
  component is vendored.

`SBOM_VERSION` (optional)
: Version of the component. Defaults to the Phoenix-RTOS version.

`CPE` (optional)
: [CPE 2.3][cpe] identifier of the component.

`PURL` (optional)
: [Package URL][purl] of the component. If neither `CPE` nor `PURL` is set, a
  `pkg:generic/phoenix-rtos/<NAME>@<version>` PURL is generated.

`LOCAL_SBOM` (optional)
: CycloneDX SBOM(s) of third-party code vendored in the component, relative to
  `LOCAL_DIR`. See [Vendored code](#vendored-code).

For example:

```make
NAME := libfoo
LOCAL_SRCS := foo.c
LOCAL_SBOM := third_party/sbom.json

include $(static-lib.mk)
```

The source directory of each component is also scanned with [REUSE][reuse] for
SPDX license identifiers and copyright notices in source files.

### Custom Makefile components

For a component that doesn't use `binary.mk` or `static-lib.mk`, set the
variables listed below and include `$(MAKES_PATH)/generate-sbom.mk`. Then add
the generated `$(SBOM_FRAG)` file as a prerequisite of the component's target.

`NAME`
: Name of the component.

`SBOM_TYPE`
: One of `binary`, `static-lib`, `kernel` or `bootloader`.

`SBOM_ARTIFACTS`
: Files built by the component. They are used to find the component in the
  image.

`SBOM_DEPS` (optional)
: Names of components linked into this one.

`SBOM_LIBS` (optional)
: Paths of libraries linked into this one, for example
  `$(PREFIX_A)libfoo.a`. Each library is attributed to the component that
  built it, so prefer it over `SBOM_DEPS` for linked libraries.

You can also set `LICENSE`, `SBOM_VERSION`, `CPE`, `PURL` and `LOCAL_SBOM`, as
described in [Makefile components](#makefile-components).

For example, the kernel `Makefile` contains:

```make
NAME := phoenix-rtos-kernel
SBOM_TYPE := kernel
SBOM_ARTIFACTS := $(PREFIX_PROG_STRIPPED)phoenix-$(TARGET_FAMILY)-$(TARGET_SUBFAMILY).elf
include $(MAKES_PATH)/generate-sbom.mk
all: $(SBOM_FRAG)
```

### Ports

Ports are described by the `license`, `license_file` and `cpe23` fields of their
[port definition](../ports/port_def.md). The source location and checksum come
from the source acquisition fields. If `cpe23` is not set, a
`pkg:generic/<name>@<version>` PURL is generated and a warning is printed.

### Vendored code

Third-party code or binaries that ship with their own CycloneDX SBOM (version
1.2 or later) can be merged into the result as subcomponents.

#### Makefile components

For code built as part of a Makefile component, list the SBOM file in
`LOCAL_SBOM`. The SBOM should list only the vendored components. Don't add
[`metadata.component`][cyclonedx-metadata-component], because the Makefile
component itself is described by the Makefile.

The licenses of the vendored components are added to the license of the Makefile
component. Each license must be an SPDX license ID, an SPDX expression, or a
license named `LicenseRef-<id>`, for example:

```json
"licenses": [
  {
    "license": {
      "name": "LicenseRef-Vendor-EULA",
      "url": "https://example.com/EULA.txt"
    }
  }
]
```

If the vendored code is modified, describe the upstream release it comes from
in [`pedigree.ancestors`][cyclonedx-pedigree-ancestors], the changes in
[`pedigree.notes`][cyclonedx-pedigree-notes], and applied upstream fixes in
[`pedigree.patches`][cyclonedx-pedigree-patches]. Don't give the component
itself the upstream [`version`][cyclonedx-version] or [`purl`][cyclonedx-purl],
because it is no longer the upstream release.

List the vendored files or directories in
[`evidence.occurrences`][cyclonedx-evidence-occurrences], with locations
relative to the SBOM file. A warning is printed for locations that
don't exist:

```json
"evidence": {
  "occurrences": [
    { "location": "third_party/foo.c" },
    { "location": "third_party/foo.h" }
  ]
}
```

#### Directly installed files

For files installed directly, for example firmware blobs, register the SBOM in
`build.project` with `b_sbom`:

```bash
b_install "${PREFIX_PROJECT}/firmware-blob/foo/foo-fw.bin" /firmware
b_sbom "${PREFIX_PROJECT}/firmware-blob/foo/sbom.json"
```

The SBOM must have [`metadata.component`][cyclonedx-metadata-component] and its
components must have SHA-256 hashes, which are used to find the files in the
image.

## SBOM contents

This section is intended for SBOM consumers.

### Structure

- [`metadata.component`][cyclonedx-metadata-component] describes the firmware
  (type `firmware`). Its `components` are the files that make up the image,
  with SHA-256 hashes.
- [`components`][cyclonedx-components] lists the components of the image. The
  component type is `operating-system` for the kernel, `firmware` for the
  bootloader, `library` for static libraries and `application` for programs.
  Ports are either `library` or `application`, depending on what they install.
- [`dependencies`][cyclonedx-dependencies] contains the firmware, which depends
  on the components found directly in the image, and the components, which
  depend on the components statically linked into them.
- Licenses in [`licenses`][cyclonedx-licenses] are concluded licenses. Licenses
  found in source files are reported in
  [`evidence.licenses`][cyclonedx-evidence-licenses], and copyright notices in
  [`evidence.copyright`][cyclonedx-evidence-copyright].
- [`evidence.occurrences`][cyclonedx-evidence-occurrences] lists where the
  component was found, in the image or, for vendored code, in the source tree. A
  location is one of the following:
  - An absolute path in the root filesystem, for example `/usr/bin/app`.
  - `<image>:<file>` for a file placed in an image, for example
    `phoenix.disk:phoenix.img`.
  - A file name in `_boot/<TARGET>`, for example `phoenix.img`.
  - For vendored code, a path in the source tree relative to the project root,
    for example `phoenix-rtos-lwip/wi-fi/hal/cy_log.h`.
- For ports, [`externalReferences`][cyclonedx-external-references] points to the
  source archive (`distribution`) or Git repository (`vcs`), with its SHA-256
  hash.
- Third-party code modified for Phoenix-RTOS has a
  [`pedigree`][cyclonedx-pedigree]: the upstream release in
  [`ancestors`][cyclonedx-pedigree-ancestors], the applied upstream fixes in
  [`patches`][cyclonedx-pedigree-patches], and a summary of the changes in
  [`notes`][cyclonedx-pedigree-notes].

### Custom properties

Phoenix-RTOS specific data is stored in [CycloneDX
properties][cyclonedx-properties] in the `phoenix:` namespace.

The following properties are set in
[`metadata`][cyclonedx-metadata-properties]:

| Property             | Description                                      |
|----------------------|--------------------------------------------------|
| `phoenix:target`     | Build target, for example `armv7a7-imx6ull-evk`. |
| `phoenix:family`     | Target family (`TARGET_FAMILY`).                 |
| `phoenix:subfamily`  | Target subfamily (`TARGET_SUBFAMILY`).           |
| `phoenix:project`    | Target project (`TARGET_PROJECT`), if set.       |
| `phoenix:product`    | Product name (`SBOM_PRODUCT`), if set.           |
| `phoenix:sbom-scope` | Value of [`SBOM_SCOPE`](#configure-the-sbom).    |
| `phoenix:mmu`        | `y` if the target has an MMU, `n` otherwise.     |

The following property is set in
[`metadata.component`][cyclonedx-metadata-component]:

| Property             | Description                                    |
|----------------------|------------------------------------------------|
| `phoenix:os-version` | Phoenix-RTOS version the firmware is based on. |

The following properties are set in
[`components[]`][cyclonedx-component-properties], if the component's source is
in the project. Paths are relative to the project root.

| Property             | Description                                    |
|----------------------|------------------------------------------------|
| `phoenix:source`     | Source directory or port definition directory. |
| `phoenix:repository` | Git repository containing `phoenix:source`.    |

[cyclonedx]: https://cyclonedx.org/
[cyclonedx-1.6]: https://cyclonedx.org/docs/1.6/json/
[spdx-expr]: https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions/
[cpe]: https://nvd.nist.gov/products/cpe
[purl]: https://github.com/package-url/purl-spec
[reuse]: https://reuse.software/
[cyclonedx-properties]: https://cyclonedx.org/docs/1.6/json/#properties
[cyclonedx-metadata-component]: https://cyclonedx.org/docs/1.6/json/#metadata_component
[cyclonedx-metadata-properties]: https://cyclonedx.org/docs/1.6/json/#metadata_properties
[cyclonedx-components]: https://cyclonedx.org/docs/1.6/json/#components
[cyclonedx-dependencies]: https://cyclonedx.org/docs/1.6/json/#dependencies
[cyclonedx-component-properties]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_properties
[cyclonedx-licenses]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_licenses
[cyclonedx-version]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_version
[cyclonedx-purl]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_purl
[cyclonedx-external-references]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_externalReferences
[cyclonedx-evidence-licenses]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_evidence_licenses
[cyclonedx-evidence-copyright]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_evidence_copyright
[cyclonedx-evidence-occurrences]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_evidence_occurrences
[cyclonedx-pedigree]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_pedigree
[cyclonedx-pedigree-ancestors]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_pedigree_ancestors
[cyclonedx-pedigree-patches]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_pedigree_patches
[cyclonedx-pedigree-notes]: https://cyclonedx.org/docs/1.6/json/#metadata_tools_oneOf_i0_components_items_pedigree_notes
