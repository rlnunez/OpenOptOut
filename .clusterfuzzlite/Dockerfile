# ClusterFuzzLite build image for OpenOptOut's Python fuzz targets (fuzz/).
# See .clusterfuzzlite/build.sh and docs/SECURITY_SCANNING.md → "Fuzzing".
#
# Pinned by digest for OpenSSF Scorecard. Dependabot keeps it up to date.
# Note: Root is required by OSS-Fuzz's compile_python_fuzzer build toolchain.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:519fa5a987e08af36052cb26ca80a0e6005b95b8c36acccf858b68a00b24bbd9

COPY . $SRC/openoptout
WORKDIR $SRC/openoptout
COPY .clusterfuzzlite/build.sh $SRC/
