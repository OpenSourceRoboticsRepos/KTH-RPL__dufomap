# CLAUDE.md

## What this is

DUFOMap (Duberg, Zhang, Jia, Jensfelt, "DUFOMap: Efficient Dynamic Awareness Mapping", RA-L 2024): removes the
points of moving objects from a map built from LiDAR scans with known poses. Ray casting finds the voxels that were
fully observed as empty at least once ("void"); every point in such a voxel is dynamic. One set of parameters for
all sensors: voxel 0.1 m, `d_s` 0.2 m (sensor noise), `d_p` 1 voxel (pose error).

## Layout

- `src/dufomap.cpp` - the whole program `dufomap_run`: reads `<folder>/pcd/*.pcd` (points in the world frame, sensor
  pose in `VIEWPOINT`), integrates all scans, then keeps the points whose voxel was never seen empty and writes
  `<folder>/dufomap_output.pcd`. `src/toml.hpp`, `src/indicators.hpp` are bundled header libraries.
- `assets/config.toml` - the settings of the paper (`resolution`, `inflate_hits_dist` = d_s, `inflate_unknown` = d_p).
- `ufomap/` - git submodule (UnknownFreeOccupied/ufomap, `fcb20f4`): the octree and the algorithm itself
  (`include/ufo/map/integration/`, `include/ufo/map/seen_free/`).
- `main.py` - example for the PyPI package `dufomap` (sources in Kin-Zhang/dufomap). It uses d_p = 2, not the 1 of
  the paper.

## Build / run (upstream)

```bash
git submodule update --init
cmake -B build -D CMAKE_CXX_COMPILER=g++-10 && cmake --build build   # C++20; libtbb-dev, liblz4-dev, liblzf-dev
./build/dufomap_run data/00 assets/config.toml
```

TBB is required in practice: without it `misses.hpp` has an unimplemented branch and nothing is removed (issue #2).

## Docker (replication)

- `Dockerfile` (upstream, unchanged): development shell that clones the repository; nothing is built or run.
- `docker/Dockerfile.demo` - Ubuntu 20.04, g++-10, the program, the PyPI package, and the evaluation tools of
  KTH-RPL/DynamicMap_Benchmark at `8b60f36`. CPU only.
- `docker/demo/run_demo.sh` - downloads sequences from Zenodo record 8160051, runs, scores, compares.
- `docker/demo/compare.py` - published scores and the 1.0 point tolerance.
- `docker/demo/python_map.py` - the same maps, offline or online, with the PyPI package; `MODE=online` runs it (
  `segment()` of 1.1.1 was not repeatable with several; fixed in 1.1.2).

```bash
docker build -t dufomap:demo -f docker/Dockerfile.demo .
docker run --rm dufomap:demo                                              # KITTI 00, about 1 min + download
docker run --rm -v $PWD/data:/data -v $PWD/work:/work -e SEQS="00 av2 semindoor 05" dufomap:demo
docker run --rm -v $PWD/data:/data -v $PWD/work:/work -e MODE=online -e SEQS="00 av2 semindoor" dufomap:demo
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/kth-rpl__dufomap:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/kth-rpl__dufomap:demo osrr/kth-rpl__dufomap:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
