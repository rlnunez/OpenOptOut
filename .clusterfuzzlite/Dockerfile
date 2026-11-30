# ClusterFuzzLite build image for OpenOptOut's Python fuzz targets (fuzz/).
# See .clusterfuzzlite/build.sh and docs/SECURITY_SCANNING.md → "Fuzzing".
#
# Pinned by digest for OpenSSF Scorecard. Dependabot keeps it up to date.
# Note: Root is required by OSS-Fuzz's compile_python_fuzzer build toolchain.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:555fd42d9373f7ca4b3dcc1f2f7c7e38b77c614ebe34a127967e08d83d7f6fae

COPY . $SRC/openoptout
WORKDIR $SRC/openoptout
COPY .clusterfuzzlite/build.sh $SRC/
