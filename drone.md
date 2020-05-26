# Drone
Although we use Drone for CI, it is somewhat modified, so this is a brain dump with some info so I don't forget

## Server
drone-server runs on cnc, modifications are largely confined to adding support for platforms other than amd64/arm64.

## drone-runner-docker
We simply patch the bits we need in the apkbuild, in this case it uses our forked versions of the drone images for platform support.

## drone-git
This represents the 'clone' portion of the pipeline, originally forked at jwh/drone-git, but now resides in the docker repo

## drone-plugins-manifest
This is used to generate multi-arch manifests, and is contained in https://github.com/jwh/drone-plugins-manifest

## drone-docker
This is used to publish docker images, and is contained in https://github.com/jwh/drone-docker
