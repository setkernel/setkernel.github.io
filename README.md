# Set Kernel

This repository is the website at <https://setkernel.github.io/>. It is one static
page where you can download the Set Kernel Root CA certificate. The main Set Kernel
site is <https://setkernel.com>.

## The certificate

The certificate is [`SetKernel.pem`](SetKernel.pem), in PEM format. You can
download it from the site or from this repository.

Before you install it as a trusted root, check what you downloaded:

```sh
openssl x509 -in SetKernel.pem -noout -subject -enddate -fingerprint -sha256
```

This prints the certificate's subject, its expiry date and its SHA-256 fingerprint.

## Run the page locally

The site has no build step and no dependencies. From the repository root:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Contributing

Read [`AGENTS.md`](AGENTS.md) before you change anything here, especially
`SetKernel.pem`. It explains how the site is laid out and deployed, and what must not
be changed without the owner.
