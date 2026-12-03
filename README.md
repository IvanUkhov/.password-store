# .password-store

The repository contains a home directory of [Pass][pass]. Best enjoyed
responsibly.

## Usage

Install the requirements and clone the repository:

```shell
brew install gnupg pass qrtool
git clone https://github.com/IvanUkhov/.password-store.git ~/.password-store
```

To export the private key, run and print:

```shell
gpg --export-secret-keys $(cat .gpg-id) | base64 | split -d -b 1000 - part-
for part in part-??; do qrtool encode -l q -o "${part}.png" < "${part}"; done
# part-01.png, part-02.png, and so on.
for part in part-??.png; do echo "<p><img src=\"${part}\" width=\"450\"><br>${part}</p>"; done > parts.html
# parts.html
```

To import the private key, scan and run:

```shell
# part-01.png, part-02.png, and so on.
for part in part-??.png; do qrtool decode "${part}" > "${part%.png}"; done
# part-01, part-02, and so on.
cat part-?? | base64 -d | gpg --import
```

[pass]: https://www.passwordstore.org/
