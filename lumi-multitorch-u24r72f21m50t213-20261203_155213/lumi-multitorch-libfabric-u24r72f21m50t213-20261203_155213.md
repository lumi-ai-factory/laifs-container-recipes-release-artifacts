# Container Image lumi-multitorch-libfabric-u24r72f21m50t213-20261203_155213

- Id: bd8471610d1c707b93216b8823700421adebd4e0c88304e885a4b67bfc0538c4
- Created: 2026-12-03T16:13:20.049116161Z

## Description

**Overview**<br>
This image builds on top of its base image by adding locally built Ubuntu
packages to enable xpmem as well as libfabric functionality for HPE's Slingshot
interconnect. It serves as a starting point for adding MPI capability to images
built on top of it and can be a useful foundation for creating images with
custom MPI stacks.

**Details**<br>
Base image: lumi-multitorch-rocm-u24r72f21m50t213-20261203_155213<br>
Components:
  - Cassini headers 12.0.1 (from https://github.com/HewlettPackard/shs-cassini-headers release tgz for 12.0.1)
  - CXI headers 1.0.0-SHS12.0.2 (from https://github.com/HewlettPackard/shs-cxi-driver commit 27f7be5)
  - libcxi 1.0.2-SHS12.0.2 (from https://github.com/HewlettPackard/shs-libcxi commit 30fa2dd)
  - Libfabric 2.1 (from https://github.com/ofiwg/libfabric commit 78d6e03)
  - xpmem 0.2 (from https://github.com/hpc/xpmem commit 3bcab55)

## Files

SHA256 checksums:

```
ebddf65d3833578378618a52baf99554d39b63941d7a36aebe5c0e4ba2608e39  lumi-multitorch-libfabric-u24r72f21m50t213-20261203_155213.Containerfile
96f7b7a7c82ec2dca28e879b80e5c2f79da0a8d9dee92d22871dba58373dc743  lumi-multitorch-libfabric-u24r72f21m50t213-20261203_155213.json
c4ccecf2cc451872e4111914ec1aa273953307cd05a1c3e743a746db7ff8886f  lumi-multitorch-libfabric-u24r72f21m50t213-20261203_155213.log
2450513dcd911cf29fbe531f9191400b66b8f052bbf5ad202982df743fd60f3f  lumi-multitorch-libfabric-u24r72f21m50t213-20261203_155213.sif
```
