Cross compile Capstan for Linux, OS X, and Windows:

```
$ goxc -arch="amd64" -os="darwin, linux, windows" -d=downloads/capstan -pv=`./scripts/version` xc
```

Upload binaries to Capstan S3 bucket:

```
$ s3cmd sync -P downloads/ s3://osv.capstan/
```