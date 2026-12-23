From version 7.3.0-rc1 on, every Myst Studio image in the Myst Docker Registry, including the `-mysql8` variant, is signed by the Myst Software build pipeline. Earlier releases are not signed. Before you run an image, you can check that it was built by Myst Software and was not changed afterwards.

Each image also carries a build provenance attestation and the Git commit it was built from. The signature covers the image index, so it also covers the provenance attestation that the index contains.

# Before you start
* Install [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) 3, or 2.6.6 or later. Earlier versions do not find the signatures.
* Log in to the Myst Docker Registry as you do for `pull.sh`.
* Save the Myst Software public key below as `myst-studio.pub`.

# The Myst Software public key

```
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEKu1j9t4ob0VKvelwiG1oHrOjg96v
VxIiKK0ZQJwW+IHu3IcNIk6lvwtELP+/icCwW/MtAA/EUutW/7/D+RWZNg==
-----END PUBLIC KEY-----
```

# Verify an image
Verify the image by its digest, so you check exactly the image you will run:

```shell
cosign verify --key myst-studio.pub --insecure-ignore-tlog=true \
    016153544533.dkr.ecr.us-east-1.amazonaws.com/myst-studio@sha256:<digest>
```

To find the digest of a version, run:

```shell
docker buildx imagetools inspect 016153544533.dkr.ecr.us-east-1.amazonaws.com/myst-studio:<version>
```

You can also verify a tag, for example `myst-studio:<version>`. cosign then checks the image that the tag points to now.

A successful check prints `The cosign claims were validated` and `The signatures were verified against the specified public key`. If the image is unsigned, was changed, or was not signed by Myst Software, cosign prints an error and exits with a non-zero code. Do not run the image in that case.

`--insecure-ignore-tlog=true` is needed because Myst Software does not record its signatures in the public Sigstore transparency log, which would publish the names of private images. The signature is still checked against the public key.

# See the Git commit and provenance

{% raw %}
```shell
docker buildx imagetools inspect 016153544533.dkr.ecr.us-east-1.amazonaws.com/myst-studio:<version> \
    --format '{{ json .Provenance }}'
```
{% endraw %}

The image label `org.opencontainers.image.revision` holds the Git commit:

{% raw %}
```shell
docker inspect --format '{{ index .Config.Labels "org.opencontainers.image.revision" }}' myst-studio:latest
```
{% endraw %}

# Offline images
The `myst-studio-docker-image-<version>.tar.gz` download for servers without internet access is not signed. To check it, compare its image ID with the image you verified in the registry.
