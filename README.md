# Keyspace explorer

An educational Bitcoin keyspace browser. It pages through every possible private key in order (64 per page) and derives each key's addresses right in the browser. An odds calculator shows why brute-forcing a funded wallet is impossible.

**Live demo:** https://chironcool416.github.io/keyspace-explorer/

## What it does

- Browse the keyspace page by page, jump to a random page, or jump to a specific page number or `0x…` key
- Click any row to see the full private key, WIF (compressed), and the legacy (compressed and uncompressed) and SegWit addresses
- A position rail shows where the current page sits in the full range of 2^256 keys
- An odds calculator compares any brute-force effort with the ~2^160 address space

## How it works

Everything is in one `index.html` with no dependencies or build step:

- **secp256k1** point math with JavaScript `BigInt`: one scalar multiplication per page, then one point addition per row
- **SHA-256** and **RIPEMD-160** written from scratch and checked against the standard test vectors
- **Base58Check** for legacy addresses and WIF, **Bech32** for `bc1q…` addresses

Key 1 gives `1BgGZ9tcN4rm9KBzDn7KprQz87SZ26SAMH` / `bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4`, the well-known reference values.

## Safety

This page makes no network requests, stores nothing and checks no balances. Never paste a real private key or seed phrase into any website.

## Run locally

Open `index.html` in any browser.
