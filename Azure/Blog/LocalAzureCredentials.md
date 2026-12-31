# Using Local Azure Credentials in Docker Containers

*Practical ways to test Azure-dependent applications locally without putting personal credentials into an image.*

A container does not automatically inherit the Azure sign-in on your host. This can make local testing tricky when an application calls Azure Storage, Key Vault, or another Azure service. In Azure, the application may use managed identity; locally, you need to provide a development credential or a test substitute.

This post walks through a few ways to do that. These examples are for local testing only. Use workload identity or the platform's managed identity for deployed workloads.

## 1. Mount the Host's Azure CLI Profile

If the image has the Azure CLI installed, mount your local Azure configuration directory read-only:

```sh
docker run --rm \
    -v "$HOME/.azure:/root/.azure:ro" \
    my-image:tag
```

This lets the CLI in the container use your existing sign-in. The destination assumes a Linux container running as root; adjust it for your image if needed. Treat the mounted profile as a credential: use it only with trusted local images, and never bake it into an image.

## 2. Pass an Access Token to the Container

If the image does not have the CLI, fetch a token on the host and pass it to the container. This example requests a token for Azure Storage:

```sh
export AZURE_STORAGE_TOKEN="$(az account get-access-token \
    --scope https://storage.azure.com/.default \
    --query accessToken \
    --output tsv)"

docker run --rm \
    -e AZURE_STORAGE_TOKEN="$AZURE_STORAGE_TOKEN" \
    my-image:tag
```

The token is a bearer credential. Do not log it, commit it, or bake it into an image. It expires, so fetch a new one when requests start failing. A raw token is not automatically used by every Azure SDK client; the examples below show ways to supply it to Python code.

## 3. Monkey-Patch `DefaultAzureCredential`

For a quick local test, replace `DefaultAzureCredential` with a small credential that returns the token from the environment. Apply the patch before importing the application module:

```py
import os
from unittest.mock import patch
from azure.core.credentials import AccessToken

class LocalCredential:
    def get_token(self, *scopes, **kwargs):
        return AccessToken(
            token=os.environ["AZURE_STORAGE_TOKEN"],
            expires_on=4102444800,
        )

patch(
    "azure.identity.DefaultAzureCredential",
    return_value=LocalCredential(),
).start()

# Import and start the application after patching.
from my_app.main import cli
cli()
```

Replace `my_app.main` and `cli` with your application's module and entrypoint. The far-future expiry is only a convenience for local testing; the actual access token still expires. Do not use this credential in production.

## 4. Use `sitecustomize.py` Without Changing the Entrypoint

Python automatically imports `sitecustomize.py` at startup when it is on `sys.path`. That lets the patch run before an entrypoint such as `uvicorn` imports your app.

`sitecustomize.py`:

```py
import os
from unittest.mock import patch
from azure.core.credentials import AccessToken

class LocalCredential:
    def get_token(self, *scopes, **kwargs):
        return AccessToken(
            token=os.environ["AZURE_STORAGE_TOKEN"],
            expires_on=4102444800,
        )

patch(
    "azure.identity.DefaultAzureCredential",
    return_value=LocalCredential(),
).start()
```

Mount the file and set `PYTHONPATH` to its directory:

```sh
docker run --rm \
    -p 8000:8000 \
    -v "$PWD/sitecustomize.py:/patches/sitecustomize.py:ro" \
    -e PYTHONPATH=/patches \
    -e AZURE_STORAGE_TOKEN="$AZURE_STORAGE_TOKEN" \
    my-image:tag
```

The image's original entrypoint runs unchanged. This affects every Python process in the container, so keep it for local testing only.

## 5. Use a Mock Managed-Identity Endpoint

If you cannot patch the application code, you can point the App Service-style managed identity endpoint variables at a small local server. This is a local testing shortcut, not a real managed identity or a production configuration.

`mock_identity.py`:

```py
import json
import os
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

TOKEN = os.environ["AZURE_STORAGE_TOKEN"]

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = json.dumps({
            "access_token": TOKEN,
            "expires_on": str(int(time.time()) + 3600),
            "resource": "https://storage.azure.com/",
            "token_type": "Bearer",
        }).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *_args):
        pass

if __name__ == "__main__":
    HTTPServer(("0.0.0.0", 8100), Handler).serve_forever()
```

Run the mock and application as services in the same Docker Compose project; do not publish the mock's port to the host.

`docker-compose.yml` (sidecar + app, same network):

```yaml
services:
  identity-mock:
    image: python:3.12-slim
    volumes:
      - ./mock_identity.py:/mock_identity.py:ro
    environment:
      AZURE_STORAGE_TOKEN: ${AZURE_STORAGE_TOKEN}
    command: python /mock_identity.py

  app:
    image: my-image:tag
    environment:
      IDENTITY_ENDPOINT: http://identity-mock:8100/token
      IDENTITY_HEADER: dummy
    depends_on:
      - identity-mock
```

The mock reports a one-hour lifetime for local SDK testing, but the access token itself may expire sooner. Keep the mock local, do not expose it to untrusted containers, and never deploy it.

## Variant: Azure ML with `MLClient`

`MLClient` uses Azure Resource Manager for control-plane operations, so it needs a token for the ARM audience rather than Azure Storage. Fetch the token with the management scope:

```sh
export AZURE_MGMT_TOKEN="$(az account get-access-token \
    --scope https://management.azure.com/.default \
    --query accessToken \
    --output tsv)"
```

Pass `AZURE_MGMT_TOKEN` into the container instead of `AZURE_STORAGE_TOKEN`. In the monkey-patch or `sitecustomize.py` example, read `AZURE_MGMT_TOKEN` in `LocalCredential`. If using the mock endpoint, read the same variable and change its `resource` value to `https://management.azure.com/`.

The client setup itself remains the usual Azure ML SDK pattern:

```py
from azure.ai.ml import MLClient
from azure.identity import DefaultAzureCredential

credential = DefaultAzureCredential()
ml_client = MLClient(
    credential,
    SUBSCRIPTION_ID,
    RESOURCE_GROUP,
    WORKSPACE_NAME,
)
```

Use the token only for local testing, and request a new one when it expires.

## Which Approach Should You Choose?

| Approach | Best suited for |
| --- | --- |
| Mount the Azure CLI profile | Quick experiments when the image already has Azure CLI |
| Pass an access token | One-off tests in an image without Azure CLI |
| Monkey-patch `DefaultAzureCredential` | A test entrypoint you control |
| `sitecustomize.py` | An entrypoint you cannot easily change |
| Mock identity endpoint | Local integration tests that need no app-code changes |

For everyday local development, use a supported developer credential where possible. In Azure, use workload identity or the platform's managed identity. Keep local tokens and mock endpoints out of production deployments.
