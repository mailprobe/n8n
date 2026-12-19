# Changelog

## 1.0.5 (2026-12-19)

- When MailProbe cannot be reached, the message says whether MailProbe could not be reached, with nothing sent, did not answer in time or lost the connection, and whether credits may have been used. It replaces the message of n8n, which suggested retrying. Get Credits stops the requests for the rest of the run, as Verify already did.

## 1.0.4 (2026-12-17)

- The node calls the MailProbe API at its own address, `https://api.mailprobe.dev`. The previous address, `https://mailprobe.dev/api/v1`, keeps working: nothing changes for a workflow, and a credential needs no change.

## 1.0.3 (2026-11-02)

- The repository moved to the MailProbe organization: [github.com/mailprobe/n8n](https://github.com/mailprobe/n8n). The package, the credential and the node link there for their documentation; the old address redirects.

## 1.0.2 (2026-10-09)

- The codex file names the node by its full identifier, `n8n-nodes-mailprobe.mailProbe`, as n8n's review asks.
- The credential and the invalid key message point to **Developer** in the MailProbe account, where a key is created and shown only once.

## 1.0.1 (2026-09-25)

- The npm package no longer ships the TypeScript build cache (`tsconfig.tsbuildinfo`): 35 kB unpacked instead of 243 kB. No change to the node itself.

## 1.0.0 (2026-09-25)

First release.

- **Email > Verify** verifies the address of each input item. Addresses go to MailProbe 20 at a time, the most the API accepts in one request, and the results come back in the input order.
- **Account > Get Credits** returns the remaining credit balance. The credential test uses the same free endpoint.
- Waits for `Retry-After` when the API rate-limits the key, and never retries a request that may already have been billed.
- Usable as a tool by the n8n AI Agent.
