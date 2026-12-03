# Research backup

This branch holds an encrypted, complete Git bundle. The restore key is delivered separately to the owner. Use the key when the decryption program prompts for the passphrase.

```sh
gpg --output benchmark.bundle --decrypt BENCHMARK_RESEARCH.bundle.gpg
git clone benchmark.bundle benchmark-research
```

The recovered repository contains its original branches, commit ancestry, tags and study files. Each backup commit on this branch is a separate recoverable snapshot.
