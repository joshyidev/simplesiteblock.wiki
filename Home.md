Like the name suggests, SimpleSiteBlock is a simple site blocker for blocking
distracting sites. It is not an ad blocker. It blocks top-level HTTP(S)
navigations and does not filter page resources, hide page elements, or modify a
page after it has loaded.

SimpleSiteBlock is a Chrome Manifest V3 extension. Blocking is implemented with
Chrome's `declarativeNetRequest` API by redirecting matching `main_frame`
requests to the extension's block page.

## Matching Model

SimpleSiteBlock is subtree-only: every valid block or allow entry matches the
host and all of its subdomains. There is no exact-host-only matching.

Examples:

- `example.com` matches `example.com` and `www.example.com`.
- `0.0.0.0 example.com` matches `example.com` and `www.example.com`.
- `||example.com^` matches `example.com` and `www.example.com`.
- `@@example.com` allows `example.com` and `www.example.com`.
- `@@||safe.example.com^` allows `safe.example.com` and its subdomains.

SimpleSiteBlock only applies these rules to top-level navigations. If a blocked
host is embedded as an image, script, iframe, or other subresource on another
site, that subresource is not blocked by SimpleSiteBlock.

## Lists

Use **Update All** to fetch enabled lists and rebuild the active dynamic rules.
List edits such as add, remove, enable, disable, URL edit, or format edit mark
the list rules as pending; those list changes take effect after the next
**Update All**. Name-only edits do not require a rebuild.

Lists and custom rules are applied as separate dynamic-rule slices. Custom rules
have higher priority than list rules, so a custom block can override a list
allow. Allow rules still win over block rules within the same slice.

### Hosts Lists

Hosts lists use hosts-file mapping lines. SimpleSiteBlock accepts mappings where
the first token is one of:

```text
0.0.0.0
127.0.0.1
::
::1
```

Examples:

```text
# Comments are ignored.
0.0.0.0 example.com
127.0.0.1 forum.example
```

Important behavior:

- Hosts entries block the host and all subdomains.
- Comments beginning with `#` are ignored.
- Local aliases such as `localhost`, `localhost.localdomain`, `broadcasthost`,
  and `local` are skipped.
- Hostnames are normalized to lowercase ASCII, so internationalized domains are
  converted to punycode.

### Adblock Lists

SimpleSiteBlock supports a small host-only subset of Adblock-style filter
syntax. This is the same syntax used by custom rules.

Supported examples:

```text
! Adblock comments are ignored.
# Hash comments are also ignored.

example.com
||example.org^
@@||allowed.example.org^
example.net # inline comments work after whitespace
```

Supported rule types:

- Bare domains, such as `example.com`, block the domain and all subdomains.
- Host rules, such as `||example.com^`, block the domain and all subdomains.
- Allow rules start with `@@` and allow the domain and all subdomains.

Allow examples:

```text
||example.com^
@@||safe.example.com^
@@example.org
```

The first rule blocks `example.com` and its subdomains. The second allows
`safe.example.com` and its subdomains. The third allows `example.org` and its
subdomains.

### Unsupported Or Skipped Adblock Syntax

SimpleSiteBlock intentionally skips rules it cannot apply to top-level,
host-only navigation blocking.

Skipped syntax includes:

- Cosmetic rules such as `example.com##.sidebar`, `#@#`, and `#?#`.
- Scriptlet-style rules containing `#%#`.
- Rules with unsupported options such as `$csp=`, `$rewrite=`,
  `$removeparam=`, `$redirect=`, `$replace=`, or `$permissions=`.
- Pattern rules such as `|https://example.com/private/*`.
- Regex rules such as `/video\d+\.js/`.
- Wildcard rules such as `*.example.com`.
- Path rules such as `example.com/banner`.
- Rules containing whitespace inside the rule body.

Other Adblock options after `$`, such as `$third-party`, are accepted but do not
change matching behavior. The rule target before `$` is what matters.

## Custom Rules

Custom rules are entered directly on the Options page. They use Adblock syntax,
not hosts-file syntax, and are limited to 1000 total block/allow domains.

Good custom rules:

```text
example.com
||social.example^
@@||work.social.example^
```

Avoid hosts-file lines in custom rules:

```text
0.0.0.0 example.com
127.0.0.1 forum.example
```

Those are valid in hosts lists, but custom rules must use Adblock syntax. To
block a host and its subdomains in custom rules, write either the host or an
Adblock host rule:

```text
example.com
||forum.example^
```

To allow a blocked domain, prefix the matching rule with `@@`:

```text
@@||allowed.example.com^
```

Empty custom rules are allowed and clear the custom-rule slice.

## Rule Limits

Chrome caps unsafe dynamic rules such as redirects. SimpleSiteBlock packs about
1000 blocked domains into each redirect rule and reserves room for custom rules,
so enabled lists can cover roughly five million blocked domains before hitting
Chrome's dynamic-rule budget.

## Troubleshooting Lists

If a list fails to import or update:

- Confirm the URL returns plain text, not an HTML page.
- Lists must be 10 MB or smaller by `Content-Length`.
- Downloaded list text must be 25 MB or smaller.
- Use hosts format only for real hosts-file mapping lines.
- Use Adblock format for bare domains, `||domain^` rules, and allow rules.
- Check for unsupported options or cosmetic filters if expected rules do not
  appear in the rule count.
