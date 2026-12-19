# site

Sites for the [Verifiable Build Format](https://verifiableformats.org/vbf/): apps whose screens are published as static
pages, each at its own address, the same for everyone, and read by search engines. It is an interface pack
([Packs](https://verifiableformats.org/vbf/specification/v0/packs)) with no kinds of its own: a site is made of the
[app](https://github.com/verifiableformats/vbf-pack-app) pack's screens and parts, and this pack checks that a file can
be published as static pages.

A screen is a page at its `path`, with its `title`, a `description` and an `image` for search results and link previews.
The screen that opens first is the home page, at `/`, and a screen at `/404` is the page shown for an address the site
does not have. A button links to another page (`go`) or opens an address (`open`). Text may be computed, such as a price
with `money`: the publisher works every expression out once, when it publishes, with no person and no records.

```json
{
  "$schema": "vbf/0",
  "name": "Hello",
  "uses": ["app@0.1.0", "site@0.1.0"],
  "parts": [
    { "id": "home", "kind": "app:Screen", "title": "Hello", "path": "/", "start": true, "children": ["hello"] },
    { "id": "hello", "kind": "app:Text", "text": "Hello, world." }
  ]
}
```

Pages are drawn from `Text`, `Image`, `Row`, `Column`, `Card`, `Button`, `Divider`, `Icon`, `Video` and `Audio`, styled
by the app's design. Parts that take input or show records stay in apps, and so do data, roles and the state of a
screen: a static page runs no script and keeps nothing between visits.

## Use it

A VBF file names the pack, at an exact version, in `uses`, beside `app`. It depends on `core@0.1.0` and `app@0.1.0`. The
[verifier](https://github.com/verifiableformats/verifier) checks a file with it:

```sh
verify check hello.vbf.json --pack <core> --packs <folder with the packs>
```

The publisher in [vbf-rust](https://github.com/verifiableformats/vbf-rust) turns a checked file into HTML and CSS.

## Problems

Each problem has a code that does not change and at least one example in [`examples/fail/`](examples/fail) that must
fail with it.

| Code | The problem |
| ---- | ----------- |
| `site.path` | The screen has no address, so it cannot be a page. |
| `site.home` | The screen that opens first is not at the address /. |
| `site.static` | The part takes input or shows records, which a static page cannot do. |
| `site.data` | The file keeps data, roles, blocks or the state of a screen, which a static site cannot. |
| `site.link` | The action does more than go to another page or open an address. |

## Check the pack

With the verifier's `verify` command on the path, Node.js 20 or later, and a folder holding the packs it is checked
with (`core` and `app`):

```sh
PACKS=../packs node tools/check.mjs
```

It runs every example in [`examples/cases.json`](examples/cases.json) and confirms that every rule has a problem above
and an example that fails with it. CI does the same with the versions pinned in
[`.github/workflows/check.yml`](.github/workflows/check.yml).

## License

[Apache 2.0](LICENSE).
