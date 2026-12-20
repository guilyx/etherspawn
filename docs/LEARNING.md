# Learning notes: etherspawn

A small React + TypeScript app, Erwin's first TypeScript project, that spawns Ethereum wallets in the browser and downloads them as a CSV. Nearly all the cryptography happens inside one call, `ethers.Wallet.createRandom()` (ethers v5.7.2). These notes open that box: random entropy → 12-word mnemonic → HD key → secp256k1 public key → Keccak-256 address → EIP-55 checksum.

## Concept map

```mermaid
flowchart LR
  R[CSPRNG<br/>crypto.getRandomValues<br/>16 bytes] --> M[BIP-39 mnemonic<br/>12 words]
  M -- PBKDF2-HMAC-SHA512<br/>2048 rounds --> S[64-byte seed]
  S -- BIP-32 / BIP-44<br/>m/44'/60'/0'/0/0 --> K[private key]
  K -- secp256k1 --> P[public key]
  P -- keccak256, last 20 bytes --> A[address]
  A -- EIP-55 --> C[checksummed 0xAbC…]
  K & M & C --> V[CSV via data: URI]
```

- **Wallet generation**: [`src/utils/utils.ts`](../src/utils/utils.ts#L5-L12), `ethers.Wallet.createRandom()` → `{ address, privateKey, mnemonic.phrase }`.
- **Batch + CSV export**: [`utils.ts`](../src/utils/utils.ts#L15-L33), a `data:text/csv` URI built with `encodeURI`.
- **Download trigger**: [`src/components/SpawnCard.tsx`](../src/components/SpawnCard.tsx#L8-L18), a hidden `<a download>` clicked from code.
- **Count input**: [`SpawnCard.tsx`](../src/components/SpawnCard.tsx#L35), `parseInt(...) || 1`.
- **What ethers does underneath** (v5.7.2, in `node_modules/@ethersproject/`): `wallet` (`createRandom`: 16 random bytes → `entropyToMnemonic` → `fromMnemonic`), `hdnode` (`defaultPath = "m/44'/60'/0'/0/0"`, PBKDF2 with 2048 rounds), `signing-key` (secp256k1 via `elliptic`), `transactions` (`computeAddress`), `address` (`getChecksumAddress`), `random` (browser build uses `crypto.getRandomValues`).
- **Shipping**: Vite build, [`deploy.yml`](../.github/workflows/deploy.yml) to GitHub Pages, [`docker/`](../docker) for local runs.

## Flashcards

<details>
<summary><b>Q:</b> What is an Ethereum private key, and what makes one valid?</summary>

**A:** A 256-bit number `k` with 1 ≤ k < n, where n is the order of the secp256k1 curve (just under 2²⁵⁶). Here it's not drawn directly: it's derived from a mnemonic (next cards). `wallet.privateKey` is that number as 32 bytes of hex: `0x` + 64 hex chars, which is exactly the format the CSV contains.

</details>

<details>
<summary><b>Q:</b> How do you go from private key to public key, and why can't you go back?</summary>

**A:** Elliptic-curve scalar multiplication on **secp256k1**: `P = k · G`, where G is the curve's fixed generator point. Computing k·G is fast (double-and-add); recovering k from P is the elliptic-curve discrete-log problem, believed infeasible at this size. ethers v5 does it with the `elliptic` library (`@ethersproject/signing-key`).

</details>

<details>
<summary><b>Q:</b> How is the address derived from the public key?</summary>

**A:** Take the 64-byte uncompressed public key (x‖y, dropping the `0x04` prefix), hash it with **Keccak-256**, keep the **last 20 bytes**. In ethers v5: `getAddress(hexDataSlice(keccak256(hexDataSlice(publicKey, 1)), 12))`. Note Keccak-256 ≠ NIST SHA3-256 (different padding), a classic source of wrong addresses.

</details>

<details>
<summary><b>Q:</b> What is the EIP-55 checksum, and how is it computed?</summary>

**A:** Mixed-case hex that catches typos without changing the address. Lower-case the 40 hex chars, Keccak-256 **those ASCII characters**, then upper-case each letter whose matching hash nibble is ≥ 8 (`getChecksumAddress` in `@ethersproject/address`). A random typo fails the check with high probability; all-lowercase addresses carry no checksum and are still accepted.

</details>

<details>
<summary><b>Q:</b> Does etherspawn use mnemonics? How many words and how much entropy?</summary>

**A:** Yes. `createRandom()` takes **16 random bytes (128 bits)** and turns them into a **12-word BIP-39** phrase: 128 bits + a 4-bit checksum (first bits of SHA-256 of the entropy) = 132 bits = 12 × 11-bit words from a 2048-word list. That phrase is the CSV's `seed` column.

</details>

<details>
<summary><b>Q:</b> Mnemonic → private key: what are BIP-39, BIP-32 and BIP-44 doing?</summary>

**A:** **BIP-39**: mnemonic → 64-byte seed with PBKDF2-HMAC-SHA512, salt `"mnemonic" + passphrase`, 2048 rounds. **BIP-32**: seed → master key → a tree of child keys (hierarchical deterministic). **BIP-44**: the path convention `m / 44' / coin' / account' / change / index`; coin 60 is Ether. ethers' default path is `m/44'/60'/0'/0/0`, the first account most wallets (e.g. MetaMask) show for the same phrase.

</details>

<details>
<summary><b>Q:</b> Why must browser key generation use a CSPRNG, and does this app?</summary>

**A:** A key is only as secret as its randomness. `Math.random()` is not cryptographically secure: its internal state can be recovered from outputs, so keys could be predicted. ethers' browser build (`@ethersproject/random`, `browser-random`) uses `crypto.getRandomValues`, and if it's missing it **throws** ("no secure random source") rather than falling back to something weak. So yes, via ethers.

</details>

<details>
<summary><b>Q:</b> Spot the performance issue: what happens when you ask for 50 wallets?</summary>

**A:** The page freezes. Each `createRandom()` runs PBKDF2 with 2048 SHA-512 rounds (pure JS in ethers' browser build) plus BIP-32 derivation, **synchronously on the main thread**. Measured on the built app in headless Chromium: 1 wallet ≈ 0.7 s, 10 ≈ 2.4 s, 50 ≈ 12.5 s, with no UI updates meanwhile. Fixes: a Web Worker, or skip the mnemonic (`new Wallet(randomBytes(32))`) when you don't need it.

</details>

<details>
<summary><b>Q:</b> <code>walletsToCsv</code> uses <code>encodeURI</code> on a <code>data:</code> URI. What would break with other content?</summary>

**A:** `encodeURI` leaves `#` (and `?`, `&`, `,`) unescaped, and `#` starts a URL fragment, so everything after it would be cut from the download. Hex keys and BIP-39 words never contain `#`, so it works here. A sturdier pattern: `URL.createObjectURL(new Blob([csv], { type: 'text/csv' }))`, which also avoids URL length limits for big files.

</details>

<details>
<summary><b>Q:</b> The disclaimer says keys are "never transmitted". What does that rely on?</summary>

**A:** On the JavaScript the server sends being honest **every time you load it**. The generation is client-side, but whoever controls the hosting or a dependency can ship code that exfiltrates keys. This app also loads `@vercel/analytics` (`src/main.tsx`). For real funds, generate offline, on an air-gapped machine or a hardware wallet, from code you've verified.

</details>

<details>
<summary><b>Q:</b> What's risky about a <code>wallets.csv</code> with keys and seed phrases?</summary>

**A:** It's plaintext in your Downloads folder: synced to cloud drives, backed up, indexed, readable by any process running as you. Anyone with a row controls that wallet, permanently. Fine for throwaway test wallets; for anything else, encrypt it (e.g. the ethers JSON keystore, scrypt-based) or don't export private keys at all.

</details>

<details>
<summary><b>Q (interview):</b> Can two people ever generate the same wallet?</summary>

**A:** In principle yes, in practice no: the mnemonic carries 128 bits of entropy, so by the birthday bound you'd need about 2⁶⁴ (≈1.8 × 10¹⁹) wallets for a 50% chance of any collision. Real-world collisions come from **bad randomness** (broken RNGs, "brain wallets" from human-chosen phrases), not from luck.

</details>

<details>
<summary><b>Q (interview):</b> How would you test wallet generation without randomness making the test flaky?</summary>

**A:** Test the deterministic parts with known vectors: the BIP-39 test vectors (entropy → mnemonic → seed), a known mnemonic → known address at `m/44'/60'/0'/0/0`, and the EIP-55 examples from the EIP. For the random part, inject the entropy source, and assert shape (`/^0x[0-9a-fA-F]{40}$/`, 12 words) and uniqueness across a batch. The repo has a codecov badge but no tests yet; the test step in `deploy.yml` is commented out.

</details>

## Try it yourself

1. **Show one address on screen** (never the key) after generating, with a copy button.
   <details><summary>Hint</summary>Keep the wallets in React state; render only <code>wallets[0].address</code>.</details>
2. **Move generation to a Web Worker** so the page stays responsive, with a progress bar.
   <details><summary>Hint</summary>Vite supports <code>new Worker(new URL('./gen.worker.ts', import.meta.url), { type: 'module' })</code>; post progress every N wallets.</details>
3. **Download with a Blob** instead of a <code>data:</code> URI.
   <details><summary>Hint</summary><code>URL.createObjectURL(new Blob([csv], { type: 'text/csv' }))</code>, then <code>URL.revokeObjectURL</code> after the click.</details>
4. **Derive many accounts from one mnemonic** (index 0..N-1 on the BIP-44 path) as an option.
   <details><summary>Hint</summary>ethers v5: <code>ethers.utils.HDNode.fromMnemonic(phrase).derivePath(`m/44'/60'/0'/0/${i}`)</code>.</details>
5. **Add tests** with BIP-39 and EIP-55 test vectors (Vitest fits a Vite project).
   <details><summary>Hint</summary>EIP-55 lists sample checksummed addresses; <code>ethers.utils.getAddress(lower)</code> must reproduce them.</details>

## Go deeper

- [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki), [BIP-32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki), [BIP-44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)
- [EIP-55: Mixed-case checksum address encoding](https://eips.ethereum.org/EIPS/eip-55)
- [ethers v5 docs](https://docs.ethers.org/v5/) (Wallet, HDNode, utilities)
- Gavin Wood, _Ethereum Yellow Paper_ (Appendix F: signing, address derivation)
- Antonopoulos & Wood, _Mastering Ethereum_, chapters 4 (Cryptography) and 5 (Wallets)
- [MDN: `Crypto.getRandomValues()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues)
