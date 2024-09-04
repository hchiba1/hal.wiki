### build

```
$ cd github/hchiba1/hal/
$ d.build hchiba1/hal2maf
```

### push

```
$ docker login --username hchiba1
$ docker push hchiba1/hal2maf
```

### usage

```
$ d.cmd hchiba1/hal2maf example.hal example.maf
```

## 公式のDockerイメージ

```
$ docker run --rm -v /etc/group:/etc/group:ro -v /etc/passwd:/etc/passwd:ro -v $(pwd):/data -u $(id -u):$(id -g) quay.io/comparative-genomics-toolkit/cactus hal2maf example.hal example.maf
```
