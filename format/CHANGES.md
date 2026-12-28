# Format Versions History

## Overview

All notable changes to the domain metadata payload formats provided by this
project will be documented in this file.

Please [open an issue](https://github.com/atc0005/domain-payload/issues) for any
entries that are unclear (or incomplete) in this document.

## Forward Format Compatibility

Automatic *forward* format compatibility (ffc) between older stable format
versions and newer stable format versions planned. Stable format version `2`
will be the first to provide this FFC conversion support by automatically
converting from format version `1`. If desired, the caller can opt out of this
automatic conversion by calling the format-specific `Decode` function (e.g.,
`format2.Decode`) with the appropriate boolean value.

The unstable format version `0` is supported only when used as the input
payload format version when decoding to a destination of the same format
version `0`; automatic *forward* format compatibility (ffc) is NOT supported
in any direction for the unstable format `0`.

## Format changes

### `format1`

v0.1.0 is the initial stable format release.

Behavioral changes since this release include:

| Change      | Pull Request                                                 | Release                                                                 |
| ----------- | ------------------------------------------------------------ | ----------------------------------------------------------------------- |
| PLACEHOLDER | [GH-XYZ](https://github.com/atc0005/domain-payload/pull/xyz) | [vX.Y.Z](https://github.com/atc0005/domain-payload/releases/tag/vX.Y.Z) |
