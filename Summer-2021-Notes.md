Ubuntu Packages:

https://github.com/Alpine-DAV/ascent/blob/develop/scripts/ci/docker/alpinedav_ubuntu_20.10_devel/Dockerfile

Quick Start:

```
git clone --recursive https://github.com/alpine-dav/ascent.git
cd ascent
python scripts/uberenv/uberenv.py --install --prefix="build" --spack-config-dir="scripts/uberenv/spack_configs/ci/ubuntu_18_devel"
```
