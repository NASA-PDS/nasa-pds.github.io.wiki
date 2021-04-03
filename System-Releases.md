## Prep for I&T

### PDS4 Information Model
1. Release PDS4 IM to development directories
2. Add security protections to new release directory to prevent public access
3. Release PDS4 IM to development directories

### Build Software

#### Tools Requiring Pre-Build

##### PDS4-JParser
```
$ build/pre-build.sh

pre-build.sh <dev_or_ops> <IM version>
     dev_or_ops - still in dev or released
     IM Version - e.g. 1D00
```

##### Validate
```
$ build/pre-build.sh
pre-build.sh <new-pds4-jparser-version>
```

2. Build and release Validate with new PDS4-JParser
2. Build and release PDS4 Information Model
3. Generate RDD (Build Summary)

#### Builds Apps


## Prep for Public Release

1. Remove security from PDS4 IM directory