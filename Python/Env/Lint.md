# Lint

## muti-repo shared namespace
Solving lint can't find the source. In user.settings add
```json
{
  "python.analysis.extraPaths": [
    "${workspaceFolder}/src",
    "${workspaceFolder}/../<the-other-repo>/src"
  ]
}
```
