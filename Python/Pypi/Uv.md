# Uv

## build whl package
```sh
uv build
```

## upload to pypi
```sh
export UV_PUBLISH_TOKEN="your-pypi-token"
uv publish
```

Or in a traditional way:
```sh
uv tool install twine
twine upload dist/* # __token__, pypi-xxxxxxxxxxxxxxxx
```

## install a local package
```sh
uv pip install --no-deps --editable .
```
