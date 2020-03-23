The latest working Phylanx is available on [dockerhub](https://hub.docker.com/layers/stevenrbrandt/phylanx.devenv/working/images/sha256-c722f6de9ae90d673177e2d0bff10f84248e5a81bc9cb819e4bc180aa64a36b6?context=explore).

If you develop on Rostam, you can use Singularity:

```sh
> singularity exec ~sbrandt/images/phylanx-devenv.simg bash
```

to build, run the following inside the container:

```sh
> export BUILD_TYPE=${BUILD_TYPE}
> build.sh install
```

By default, build.sh will install phylanx into `~/phylanx`.

If you wish to make sure cmake is run or re-run, add `config` to the build.sh args.
```
> build.sh config install
```

Any args other than `config` will be passed to make, so you can run `build.sh install tests` etc.