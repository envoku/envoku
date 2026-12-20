# Hi, I'm envoku (￣▽￣)ノ

Student, open-source enthusiast, Rust fan (｡•̀ᴗ-)✧

I write Rust for fun and to learn. I like reading source code, fixing small things, and figuring out how a tool works underneath. I also vibe code with AI: it helps me sketch an idea fast, then I go read the code myself (´･ω･`)

### Focus

- Systems programming & CLI tools in Rust (ง •̀_•́)ง
- Developer tooling, internals, and AI-assisted workflows
- Git, Linux, Markdown, and small open-source fixes (•̀ᴗ•́)و

### Featured Project

**[qel](https://github.com/envoku/qel)** — a self-contained, pure-Rust Git implementation.

- Object store, index, packfiles/deltas, wire protocols v0 & v2, and native SSH/HTTPS transports — all Git semantics written in-tree
- Bidirectional interop with real `git` (`git fsck --strict`, `upload-pack` / `receive-pack`, reflogs, stashes, tags, `format-patch` / `git am`)
- Only byte- and wire-level crates (`flate2`, `sha1`, `crc32fast`, `ureq`/`rustls`, `russh`/`tokio`) — no `curl`, `ssh`, or OpenSSL needed
- Ships with an installable agent skill (`qel install-skill`)

```sh
curl -fsSL https://raw.githubusercontent.com/envoku/qel/main/install.sh | sh
```

### Elsewhere

Still figuring out what to build next, and enjoying the detour (・ω・)

- GitHub: [@envoku](https://github.com/envoku)
- Email: [envoku@icloud.com](mailto:envoku@icloud.com)

Working on Rust, open source, or vibe coding? Ping me — I'm up for a chat ( •̀ ω •́ )✧
