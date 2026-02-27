# My Enclave App

A Go application that runs inside an [AWS Nitro Enclave](https://aws.amazon.com/ec2/nitro/nitro-enclaves/) using the [Introspector Enclave](https://github.com/ArkLabsHQ/introspector-enclave) framework.

## Prerequisites

- Go 1.22+
- Docker
- [Nix](https://nixos.org/)
- AWS CLI v2
- AWS CDK CLI (`npm install -g aws-cdk`)
- jq

## Quick Start

### 1. Install the enclave CLI

```sh
go install github.com/ArkLabsHQ/introspector-enclave/cmd/enclave@latest
```

### 2. Configure

Edit `enclave/enclave.yaml`:

- Set `account` to your AWS account ID
- Set `name` to your app name
- Configure `secrets` as needed

### 3. Set up app hashes

```sh
enclave setup
```

This auto-detects your GitHub remote and computes all Nix hashes.

### 4. Build

```sh
enclave build
```

Produces a reproducible EIF image with deterministic PCR0 measurements.

### 5. Deploy

```sh
enclave deploy
```

Creates the full AWS stack: VPC, EC2, KMS key, IAM roles, and secrets.

### 6. Verify

```sh
enclave verify
```

Verifies the running enclave's attestation document matches your local build.

## Writing Your App

Your app is a plain Go HTTP server. No SDK imports needed.

- Listen on `ENCLAVE_APP_PORT` (default 7074)
- Read secrets from environment variables (e.g. `APP_SIGNING_KEY`)
- The enclave supervisor handles TLS, attestation, and response signing

See [Introspector Enclave documentation](https://github.com/ArkLabsHQ/introspector-enclave) for the full reference.
