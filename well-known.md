---
layout: default
title: "/.well-known/: a field guide"
description: What the /.well-known/ directory is, the endpoints you'll meet most, with real examples for identity and auth, security and package registries such as Terraform's.
permalink: /well-known/
---

# /.well-known/: a field guide

Lots of software needs to find something out about a domain before it can talk to it. Where's the login page? Which keys sign this site's tokens? Who do I tell about a security bug? Is this host a Terraform registry, and where's its API?

The answer is often the same: look under **`/.well-known/`**. This page explains what that directory is, then goes through the endpoints I meet most, with real responses fetched from live services (checked in December 2026).

## The idea

[RFC 8615](https://www.rfc-editor.org/rfc/rfc8615) reserves the path `/.well-known/` at the root of every website for "site-wide metadata". A standard that needs a fixed location registers a name under it with IANA, and from then on any client can fetch `https://example.com/.well-known/<name>` without being told where to look.

That fixes two problems:

- **No guessing.** Before RFC 8615, standards grabbed root paths such as `/robots.txt` and `/favicon.ico` one at a time, and could collide with real pages.
- **No configuration.** Give a client a hostname, or an email address or an account name, and it can discover everything else from there.

A few rules of thumb:

- It's always at the **root** of the host: `https://example.com/.well-known/...`, never under a sub-path.
- It's **public by design**. Everything in it is meant to be read by anyone, so it's no place for secrets. Attackers read it too: an `openid-configuration` tells you exactly which grant types a server accepts.
- The official list is the IANA [Well-Known URIs registry](https://www.iana.org/assignments/well-known-uris/). Not everything you'll see in the wild is registered there.

You can explore any of these with `curl`:

```bash
curl -s https://budgester.com/.well-known/security.txt
curl -s https://accounts.google.com/.well-known/openid-configuration | jq .
```

## Identity and auth

This is where `/.well-known/` does the most work. Most identity and auth software finds its settings this way.

### `openid-configuration`: OpenID Connect discovery

An OpenID Connect provider publishes one JSON document that tells clients everything they need: the issuer name, the login and token endpoints, the scopes and grant types it supports, and, most importantly, `jwks_uri`, where its public signing keys live. Libraries only need the issuer URL; they fetch the rest from here.

Google's, cut down:

```json
{
  "issuer": "https://accounts.google.com",
  "authorization_endpoint": "https://accounts.google.com/o/oauth2/v2/auth",
  "device_authorization_endpoint": "https://oauth2.googleapis.com/device/code",
  "token_endpoint": "https://oauth2.googleapis.com/token",
  "userinfo_endpoint": "https://openidconnect.googleapis.com/v1/userinfo",
  "jwks_uri": "https://www.googleapis.com/oauth2/v3/certs",
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "email", "profile"]
}
```

It isn't only for people logging in. Anything that issues signed tokens can publish one, and that's how **workload identity** works:

- **GitHub Actions** issues an OIDC token to each workflow run. Its discovery document at `https://token.actions.githubusercontent.com/.well-known/openid-configuration` has no login page at all, just an issuer, a `jwks_uri` and a long list of claims (`repository`, `ref`, `environment`, `workflow` and more). AWS, Google Cloud and Azure fetch it to check a workflow's token before handing over short-lived cloud credentials. That's the mechanism behind my [plan-on-PR, apply-on-merge pipeline](/2026/11/plan-on-pull-request-apply-on-merge-with-github-oidc.html): no stored AWS keys anywhere.
- **GitLab** does the same for CI jobs, from `https://gitlab.com/.well-known/openid-configuration`.
- **Kubernetes** API servers publish one for their service account issuer (with the keys at `/openid/v1/jwks`), so a pod's service account token can be trusted outside the cluster, for example by AWS IAM Roles for Service Accounts.
- **SPIFFE/SPIRE** has an OIDC Discovery Provider that serves the same document, so SPIFFE JWT-SVIDs can be checked by anything that understands OIDC, cloud IAM included.

If OAuth and OIDC themselves are fuzzy, I explained them with [The Princess Bride](/2026/12/oauth-and-openid-connect-explained-with-the-princess-bride.html).

### JWKS: the signing keys

The **JSON Web Key Set** is the list of public keys a token issuer signs with. Each key has a `kid` (key ID); a token's header names the `kid` it was signed with, and the verifier picks the matching key from the set.

`/.well-known/jwks.json` is a common convention, but don't hard-code it: the real location is whatever `jwks_uri` says. GitHub uses `/.well-known/jwks`, Google `https://www.googleapis.com/oauth2/v3/certs`, GitLab `/oauth/discovery/keys`.

Two operational points:

- **Cache it, but refetch on an unknown `kid`.** Issuers rotate keys, publishing the new one before signing with it. A verifier that never refreshes breaks at rotation; one that fetches on every request hammers the issuer.
- **Pin the issuer, not the keys.** Trust comes from fetching the keys over HTTPS from the issuer you expect, so check the token's `iss` claim against your configuration before you trust its signature.

### `oauth-authorization-server` and `oauth-protected-resource`

Plain OAuth 2.0 (without OpenID Connect) has its own metadata document, [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414), at `oauth-authorization-server`. It looks much like `openid-configuration`.

The newer [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) goes the other way: an API (the *resource*) publishes `oauth-protected-resource` to say which authorisation server issues tokens for it. A client that gets a `401` can discover where to log in without being configured for it. The Model Context Protocol (MCP) uses exactly this, which is how an AI assistant connects to a new MCP server with just its URL. GitHub's MCP server, for example:

```json
{
  "resource": "https://api.githubcopilot.com/mcp/",
  "authorization_servers": ["https://github.com/login/oauth"],
  "scopes_supported": ["repo", "read:org", "read:user", "..."],
  "bearer_methods_supported": ["header"],
  "resource_name": "GitHub MCP Server"
}
```

### `webfinger`: from an address to an account

[WebFinger](https://www.rfc-editor.org/rfc/rfc7033) turns something like `user@example.com` into links about that account. It's how Mastodon finds `@Gargron@mastodon.social`, and OpenID Connect can use it to work out which provider handles an email address.

```bash
curl -s 'https://mastodon.social/.well-known/webfinger?resource=acct:Gargron@mastodon.social'
```

```json
{
  "subject": "acct:Gargron@mastodon.social",
  "aliases": ["https://mastodon.social/@Gargron"],
  "links": [
    { "rel": "self", "type": "application/activity+json",
      "href": "https://mastodon.social/users/Gargron" }
  ]
}
```

### Passwords and passkeys

- **`change-password`** redirects to the site's change-password page, so a password manager can send you straight there after spotting a reused or leaked password. GitHub's returns a `301` to `https://github.com/settings/security`.
- **`webauthn`** lists other origins allowed to use the same passkeys, for companies whose sign-in spans several domains.
- **`passkey-endpoints`** points to where you enrol and manage passkeys.

## Security

### `security.txt`

[RFC 9116](https://www.rfc-editor.org/rfc/rfc9116) gives researchers one place to find out how to report a vulnerability. Only `Contact` and `Expires` are required. Google's:

```
Contact: https://g.co/vulnz
Contact: mailto:security@google.com
Encryption: https://services.google.com/corporate/publickey.txt
Acknowledgments: https://bughunters.google.com/
Policy: https://g.co/vrp
Expires: 2030-04-01T00:00:00z
```

[This site has one](/.well-known/security.txt). Two things caught me out:

- **Jekyll (and so GitHub Pages) ignores folders starting with a dot.** The file only published once `_config.yml` had `include: [.well-known]`.
- **`Expires` is meant to be less than a year ahead.** An expired file is treated as stale, so put a reminder in your calendar to renew it.

### Certificates: `acme-challenge` and `pki-validation`

When Let's Encrypt (or any [ACME](https://www.rfc-editor.org/rfc/rfc8555) CA) checks you control a domain over HTTP, it asks your client to serve a token at `/.well-known/acme-challenge/<token>`, then fetches it. Commercial CAs do the same for manual validation under `pki-validation/`. If certificate renewals fail, a redirect or a firewall on this path is a common cause.

### `mta-sts.txt`

The policy that tells other mail servers to insist on TLS when delivering to your domain ([MTA-STS](https://www.rfc-editor.org/rfc/rfc8461)). It's an exception to the root rule: it lives on a dedicated host, `https://mta-sts.example.com/.well-known/mta-sts.txt`.

### `openpgpkey`: Web Key Directory

WKD lets `gpg --locate-keys user@example.com` fetch someone's public key from their own domain, under `/.well-known/openpgpkey/hu/<hash of the local part>`, instead of relying on keyservers.

### `csaf`: security advisories as data

Vendors publish machine-readable security advisories and VEX statements ("is my product actually affected by this CVE?") in the [CSAF](https://docs.oasis-open.org/csaf/csaf/v2.0/csaf-v2.0.html) format, and the discovery point is `/.well-known/csaf/provider-metadata.json`. Red Hat's lists feeds for advisories, VEX documents and the OpenPGP keys that sign them. Scanners and SBOM tools use it to cut down false positives.

## Package registries and developer tools

This is where `/.well-known/` gets less attention, but you're using it every time you run `terraform init`.

### Terraform and OpenTofu: `terraform.json`

Terraform's module and provider addresses start with a hostname: `registry.terraform.io/hashicorp/aws`, or `app.terraform.io/my-org/vpc/aws` for a private registry. Before downloading anything, Terraform does **remote service discovery**: it fetches `https://<hostname>/.well-known/terraform.json` to learn where that host's APIs live.

The public Terraform Registry:

```json
{"modules.v1":"/v1/modules/","providers.v1":"/v1/providers/"}
```

The OpenTofu registry (`registry.opentofu.org`) answers with exactly the same document, because OpenTofu kept the protocol. HCP Terraform (`app.terraform.io`) advertises much more:

```json
{
  "modules.v1": "/api/registry/v1/modules/",
  "providers.v1": "/api/registry/v1/providers/",
  "components.v3": "/api/registry/v3/components/",
  "motd.v1": "/api/terraform/motd",
  "state.v2": "/api/v2/",
  "tfe.v2": "/api/v2/",
  "versions.v1": "https://checkpoint-api.hashicorp.com/v1/versions/"
}
```

Each key is a service name and version; the value is a base URL, relative to the host or absolute. A host can also advertise **`login.v1`**, an OAuth client description that `terraform login <hostname>` uses to get you an API token through your browser.

That makes running a **private registry** straightforward: serve a `terraform.json` that points `modules.v1` and/or `providers.v1` at your implementation of the registry API, and any Terraform or OpenTofu can use it by hostname. Artifactory, GitLab's Terraform module registry and the open-source registries all work this way.

### `funding-manifest-urls`

Part of [FLOSS/fund](https://floss.fund/): a project's `funding.json` manifest can be hosted anywhere, and the project's domain lists the manifests it vouches for at `/.well-known/funding-manifest-urls`. It proves the people asking for money actually control the project's website.

### Chrome DevTools: `appspecific/com.chrome.devtools.json`

`appspecific/` is the registered namespace for vendor-specific files. If you've seen 404s for `/.well-known/appspecific/com.chrome.devtools.json` in a dev server's log, that's Chrome looking for a project folder to link to DevTools Workspaces, so edits in DevTools can save straight to your source files. It's only requested from `localhost`.

### Not everything uses it

Plenty of tools solve the same problem differently, which is worth knowing when you go looking:

- **Go modules** find a module's code through an HTML `<meta name="go-import">` tag, fetched with `?go-get=1`.
- **Container registries** use the OCI distribution API at `/v2/`.
- **Helm** reads an `index.yaml` at the repository URL.

## Apps and federation, briefly

| Path | What it does |
| --- | --- |
| `apple-app-site-association` | Lets an iOS app open your links (universal links) and share saved passwords with your site. |
| `assetlinks.json` | Android's equivalent: App Links and shared credentials, pinned by the app's signing-certificate fingerprint. |
| `matrix/server`, `matrix/client` | Lets a Matrix homeserver run on another host. `matrix.org` returns `{ "m.server": "matrix-federation.matrix.org:443" }`. |
| `nodeinfo` | Fediverse servers' software name, version and usage stats. |
| `host-meta` | WebFinger's older predecessor, still used by some fediverse software. |
| `caldav`, `carddav` | Redirect calendar and contacts apps to the real CalDAV and CardDAV endpoints. |
| `atproto-did` | Proves you own a domain used as a Bluesky handle. |
| `gpc.json` | Says whether the site honours the Global Privacy Control signal. |

## Summary

- `/.well-known/` is the standard place for a domain to describe itself to software.
- For identity, `openid-configuration` and `jwks_uri` underpin both human logins and keyless workload identity (GitHub Actions, GitLab CI, Kubernetes, SPIFFE).
- For security, publish a `security.txt` and keep its `Expires` current; let ACME, MTA-STS, WKD and CSAF do the rest.
- For infrastructure as code, `terraform.json` is what turns any hostname into a module or provider registry.
- It's all public. Read your own the way an attacker would.
