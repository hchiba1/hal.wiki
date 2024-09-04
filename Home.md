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

## バイナリ
https://github.com/ComparativeGenomicsToolkit/cactus/releases/download/v2.9.0/cactus-bin-v2.9.0.tar.gz
をダウンロードして、解凍すると、`bin/`の下に`hal2maf`がある。
