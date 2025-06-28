## Encryption with SOPS

Doco-CD supports the encryption of sensitive data in your deployment files with [SOPS](https://getsops.io/).

### Usage with SOPS and age

> [!NOTE]
> I recommend to use [SOPS with age](https://getsops.io/docs/#encrypting-using-age) for encrypting your deployment files.

For this, you need to 

1. Install [age](https://age-encryption.org/) on your system 
2. Create an age key pair.
   ```sh
   age-keygen -o sops_age_key.txt
   ```
3. Encrypt your files with SOPS using the age **public** key, see [SOPS: Encrypting using age](https://getsops.io/docs/#encrypting-using-age).
4. Set one of the following environment variables below for doco-cd to use the age key with SOPS:

  | Key                 | Type   | Description                                                                                            |
  |---------------------|--------|--------------------------------------------------------------------------------------------------------|
  | `SOPS_AGE_KEY`      | string | The age **secret** key [See the [SOPS docs](https://getsops.io/docs/#encrypting-using-age)             |
  | `SOPS_AGE_KEY_FILE` | string | The path inside the container to the file containing the age **secret** key (e.g. `/sops_age_key.txt`) |

### Example

Example of a `docker-compose.yml` file using SOPS with age:

Use the [docker-compose.yml](https://github.com/kimdre/doco-cd/blob/main/docker-compose.yml) as the base reference and add the following lines to it:

```yaml
services:
  app:
    environment:
      SOPS_AGE_KEY_FILE: /run/secrets/sops_age_key # docker secrets are always mounted to /run/secrets/
    secrets:
      - sops_age_key

secrets:
  sops_age_key:
    file: ./sops_age_key.txt
```

More different usage examples like using SOPS with PGP/GPG can be found in the [SOPS documentation](https://getsops.io/docs/).
