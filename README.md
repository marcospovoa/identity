# Marcos Thomassen Povoa: public PGP keys

The public PGP keys of Marcos Thomassen Povoa, founder of [Stormberry AS](https://stormberry.as/). Use them to check my signatures and to send me encrypted email.

## Rotation

I replace my key every year. The key in use is valid for four months at a time, and I extend it every quarter. An extension changes only the expiry date, never the fingerprint.

- `marcos.asc` is always the key in use now.
- `marcosYYYY.asc` is the key of one year, for example `marcos2027.asc`. It stays here forever, so you can still check a signature from an earlier year.

## The key in use now

| | |
|---|---|
| File | [`marcos.asc`](./marcos.asc) (the same key as [`marcos2027.asc`](./marcos2027.asc)) |
| Fingerprint | `FF8F 1905 79A1 3D0B E51C  DA8D 7B6D 9B81 C4B6 A191` |
| User IDs | `Marcos Thomassen Povoa (2027-key) <marcos@stormberry.as>`<br>`Marcos Thomassen Povoa (2027-key) <hello@marcospovoa.com>` |
| Algorithm | RSA-4096 |
| In use since | 19 December 2026 |
| Valid until | 19 April 2027, extended every quarter |

## Earlier keys

| File | Fingerprint | Status |
|---|---|---|
| [`marcos2026.asc`](./marcos2026.asc) | `48C5 C81F 7A0C A9FC 3707  8821 0067 D2C3 9AB7 D5BC` | Replaced on 19 December 2026. Expires on 2 January 2027. Not revoked: signatures made with it stay valid. |

## Transition from 2026 to 2027

[`transition-2027.txt`](./transition-2027.txt) is signed by both keys, and each key certifies the other:

```bash
gpg --import marcos2026.asc marcos2027.asc
gpg --verify transition-2027.txt.2026.asc transition-2027.txt
gpg --verify transition-2027.txt.2027.asc transition-2027.txt
gpg --check-sigs FF8F190579A13D0BE51CDA8D7B6D9B81C4B6A191   # shows the certification by the 2026 key (0067D2C39AB7D5BC)
```

## Import the key

```bash
# Download the key in use now and add it to GnuPG
curl -s https://raw.githubusercontent.com/marcospovoa/identity/main/marcos.asc | gpg --import
# Show the fingerprint, and compare it with the one above
gpg --fingerprint marcos@stormberry.as
```

## Check every file at once

`MANIFEST.txt` lists every key file with its fingerprint and SHA-256, and it is signed by the key in use:

```bash
gpg --verify MANIFEST.txt
```

## Other copies

The same keys are published in four more places. If one copy differs from the others, do not trust it, and tell me.

- [StormberryAS/identity](https://github.com/StormberryAS/identity), the source of truth.
- [keys.openpgp.org](https://keys.openpgp.org/search?q=marcos%40stormberry.as).
- [stormberry.as/marcos.asc](https://stormberry.as/marcos.asc).
- [marcospovoa.com/marcos.asc](https://marcospovoa.com/marcos.asc).

## Contact

[marcospovoa.com](https://marcospovoa.com/), hello@marcospovoa.com.
