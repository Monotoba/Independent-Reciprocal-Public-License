# Dependency compatibility — preliminary
IRPL is not standard AGPL. Do not assume GPL or AGPL covered code can be combined or relicensed under IRPL. Additional restrictions create serious compatibility concerns.

VirtualLab candidate dependencies for review: Qt 6 (module-specific LGPL/GPL/commercial options), PortAudio (MIT-style), KissFFT (BSD-3-Clause), Catch2 (BSL-1.0), Google Benchmark (Apache-2.0), libusb (LGPL-2.1-or-later), Eigen (MPL-2.0). Confirm exact versions, transitive dependencies, linking and distribution obligations. Permissive or LGPL-compatible arrangements may be feasible, but no compatibility conclusion has been established.

Review official license texts, notices and source obligations for every shipped dependency. See https://www.qt.io/licensing/ and https://www.gnu.org/licenses/gpl-faq.html. Maintain an SBOM and independent review before adoption.
