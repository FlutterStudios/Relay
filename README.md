# Relay : Transfer files to pc

Wireless Android-to-Windows file transfer using the Windows built-in Nearby Sharing receiver.

## Product overview

Relay is designed to send files from a phone to a Windows PC without installing a separate receiver application on the PC. The user selects files, chooses a nearby computer, and accepts the transfer in Windows.

## Key features

- Nearby PC discovery, connection guidance and device verification.
- Single-file and batch transfers with progress and cancellation.
- Transfer history and management of trusted PCs.
- Local networking and background transfer handling.

## Engineering case study

| Challenge | Approach |
| --- | --- |
| Cross-platform interoperability | Native Kotlin implementation of the compatible discovery and transfer workflow. |
| Device discovery | Bluetooth Low Energy discovery with local network connectivity checks. |
| Safe transfer state | Device authentication, protected communication and receiver-confirmed completion. |
| Large files | Streamed transfer, progress accounting and lifecycle handling without loading entire files into memory. |

**Architecture:** Android file picker → discovery and connection checks → authenticated local transfer engine → Windows Nearby Sharing acceptance and receipt.

## Measured development benchmark

A direct phone-hotspot test on a Pixel 4a 5G and Windows PC using Relay Personal v69 measured the following payload transfer rates:

| File size | Average | Peak |
| --- | ---: | ---: |
| 512 MiB | 14.60 MB/s | 18.74 MB/s |
| 1 GiB | 15.08 MB/s | 18.42 MB/s |
| 2 GB | 13.89 MB/s | 20.43 MB/s |

All three files passed SHA-256 integrity checks and receiver-confirmed completion. These are internal test results from one setup, not guaranteed speeds or general compatibility claims.

## Technology stack

Kotlin · Android SDK · Bluetooth LE · Wi-Fi · TCP/IP · Cryptographic authentication

## Availability

In development. Windows Nearby Sharing must be enabled on compatible computers; local network conditions affect performance. Public release is not yet claimed.

This is a documentation-only showcase. No application source code or APKs are distributed here. A Google Play link will be added when the app is publicly available.
