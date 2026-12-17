---
date: 2026-12-17 12:00:00 +0000
title: "OAuth and OpenID Connect, explained with The Princess Bride"
---

Most engineers I work with half-understand OAuth. They know there's a redirect, a code and a token, and that you put the token in an `Authorization` header. The trouble starts with the questions underneath: why the code exists at all, what an ID token is for, and why "we log people in with their access token" is a bug.

So here's OAuth 2.0 and OpenID Connect (OIDC) told through The Princess Bride. The film is the through-line; the protocol details are real.

## The cast

OAuth has four roles:

- **Resource owner: Buttercup.** The user. The things being protected are hers.
- **Client: Westley.** The application that wants to do something on Buttercup's behalf. In OAuth the client is the app, not the person.
- **Resource server: Prince Humperdinck's castle.** The API that holds Buttercup's things. The guards at the gate check every token before anyone gets in.
- **Authorization server: Miracle Max.** The one party everyone trusts to check who Buttercup is, ask her what she agrees to, and hand out tokens. In real life that's Entra ID, Okta, Keycloak, Google, Auth0 and the like.

The whole point of OAuth is that Westley gets into the castle with something Max gave him, and never with Buttercup's password.

## Vizzini's cups: never hand over the password

Before OAuth, if an app wanted your email or your photos, it asked for your username and password and logged in as you. That's Vizzini's battle of wits. You're asked to trust a cup someone else has prepared, and it turns out both cups are poisoned:

- The app now holds a credential that can do **everything** you can, not just the one thing it needed.
- You can't take access away from that one app without changing your password everywhere.
- The real service can't tell the app apart from you, so MFA and anomaly detection get in the way or get turned off.
- Every app that stores your password is one more place for it to leak from.

OAuth replaces the password with a **token**: limited in what it can do, limited in time, issued to one app, and revocable on its own. The grant that let an app swap your password for a token (the "resource owner password credentials" grant) is the poisoned cup in protocol form, and the current OAuth security guidance ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)) says not to use it.

## "As you wish": scopes and consent

Early in the film, Buttercup hands Westley a pair of pitchers: "Farm boy, fill these with water." The request is specific: these pitchers, water. Westley's "As you wish" agrees to exactly that, and he doesn't take it as permission to run the farm. Polishing her horse's saddle is a separate job, and she asks for it separately.

That's a **scope**: one named, limited piece of access. In OAuth the asking runs the other way round, so the client asks and the user agrees, but the shape is the same. Westley the app asks for the scopes he needs, such as `read:calendar`, `repo` or `openid email` (or, on the farm, `fill:pitchers`). Max shows Buttercup a consent screen: "Westley would like to fill your pitchers with water." If she agrees, the tokens Max issues carry that scope and nothing else. The castle won't let Westley polish the saddle with them. If he needs that later, he asks again, and Buttercup gets a new consent screen for just that ("incremental consent").

Two things people get wrong here:

- **Scopes are what the app may do, not what the user may do.** The resource server still checks Buttercup's own permissions. A token with `write:orders` doesn't let her edit someone else's order.
- **Ask for the least you need.** A consent screen asking for everything trains users to click yes without reading, which is exactly what phishing apps rely on ("consent phishing").

## The authorization code flow with PKCE, step by step

This is the flow you should use for almost everything with a user in front of it: web apps, single-page apps and mobile apps. (Machine-to-machine jobs with no user use the client credentials grant instead; more on that at the end.)

```text
Buttercup        Westley (client)         Miracle Max (auth server)     Castle (API)
    |                   |                            |                        |
    |  "log in"         |                            |                        |
    |------------------>|                            |                        |
    |                   | 1. make code_verifier,     |                        |
    |                   |    code_challenge, state   |                        |
    |  2. redirect to /authorize?...                 |                        |
    |<------------------|                            |                        |
    |  3. sign in, consent ("As you wish")           |                        |
    |----------------------------------------------->|                        |
    |  4. redirect back with ?code=...&state=...     |                        |
    |<-----------------------------------------------|                        |
    |------------------>|                            |                        |
    |                   | 5. check state             |                        |
    |                   | 6. POST /token: code + code_verifier                |
    |                   |--------------------------->|                        |
    |                   |  access, refresh, ID token |                        |
    |                   |<---------------------------|                        |
    |                   | 7. Authorization: Bearer <access token>             |
    |                   |---------------------------------------------------->|
```

**1. Westley prepares.** Before sending Buttercup anywhere, the client makes three random values:

- a **code verifier**: a long random string it keeps to itself;
- a **code challenge**: `BASE64URL(SHA256(code_verifier))`, which it's happy to send in the open;
- a **state** value, tied to this browser session (and for OIDC, a **nonce** too).

**2. Redirect to the authorization server.** The browser goes to Max's `/authorize` endpoint:

```
GET /authorize?response_type=code
  &client_id=westley
  &redirect_uri=https://westley.example/callback
  &scope=openid%20profile%20read:calendar
  &state=af0ifjsldkj
  &nonce=n-0S6_WzA2Mj
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
```

**3. Buttercup signs in to Max, not to Westley.** Her password (and MFA) only ever goes to the authorization server. Then she sees the consent screen and agrees.

**4. Max sends her back with a code.** The browser is redirected to the `redirect_uri` with a short-lived, single-use **authorization code** and the same `state`. The code is useless on its own, which is the point: it travels through the browser, history and logs, where tokens shouldn't.

**5. Westley checks `state`.** If it doesn't match what this session sent, stop. Otherwise an attacker could get your app to complete *their* login in *your* user's browser (login CSRF).

**6. Swap the code for tokens.** This is a direct back-channel call from the client to Max, not through the browser:

```
POST /token
grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https://westley.example/callback
&client_id=westley
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

A server-side app also authenticates itself here (a client secret, or better, a signed assertion or mTLS). Max checks that `SHA256(code_verifier)` matches the challenge from step 2, and returns tokens.

**7. Call the API.** Westley sends the access token to the castle in the `Authorization: Bearer` header, and the guards check it.

## The Fire Swamp: what PKCE, state and nonce protect against

The Fire Swamp has three dangers, and Westley gets through because he works out how each one behaves. The flow above has three protections for the same reason:

- **Rodents of Unusual Size: code interception.** On a phone, another app can register the same custom URL scheme and grab the code on its way back. In a browser, codes leak through logs and referrers. **PKCE** makes a stolen code worthless: without the code verifier, which never left Westley, the token endpoint won't redeem it. Use PKCE for every client, including server-side ones.
- **Lightning sand: redirect URIs.** If Max will send codes to any URL that roughly matches, an attacker supplies their own. Register exact redirect URIs, and have the authorization server compare them exactly. No wildcards.
- **Flame spurts: CSRF and replay.** `state` ties the response to the request your app made. `nonce` goes into the ID token so the client can reject an ID token that was issued for some other login and replayed into this one.

## The tokens

### Access token: the Dread Pirate Roberts

The best idea in the film, for security people, is that the Dread Pirate Roberts isn't a person. It's a name passed from one man to the next. The crew are afraid of the name, and nobody checks who's wearing the mask.

That's a **bearer token**. Whoever holds it can use it. The castle doesn't ask "are you really Westley?"; it checks the token is valid, unexpired, issued by Max, meant for this castle, and carries the right scopes. So:

- **Keep them short-lived.** Minutes to an hour, not days.
- **Keep them out of logs, URLs and browser storage** that scripts can read. For single-page apps, a "backend for frontend" that holds the tokens server-side and gives the browser a cookie is the safest pattern.
- **Check the audience.** A token Max issued for a different castle shouldn't open this one. If your access tokens are JWTs ([RFC 9068](https://www.rfc-editor.org/rfc/rfc9068)), validate `iss`, `aud`, `exp` and the signature on every request.
- **Where it matters, bind the token to its holder.** DPoP ([RFC 9449](https://www.rfc-editor.org/rfc/rfc9449)) and mTLS-bound tokens mean a stolen token is useless without the matching private key: the mask only works on the face it was made for.

The access token is meant for the castle, not for Westley. The client should treat it as an opaque string and not make decisions by reading what's inside.

### Refresh token: Fezzik

Fezzik is big, strong, loyal and kept in reserve. When Westley can't move, Fezzik carries him. A **refresh token** is long-lived, sent only to the authorization server's token endpoint (never to the castle), and used to get a new access token when the old one runs out, without dragging Buttercup back through the login screen.

Because it lives longer, guard it harder:

- Store it server-side if you can.
- For public clients (single-page and mobile apps), use **refresh token rotation**: each use returns a new refresh token and invalidates the old one. If an old one is ever used again, the authorization server knows one was stolen and can revoke the whole chain.
- Revoke it when the user logs out or removes the app.

### "Mostly dead" vs "all dead"

Miracle Max's distinction between mostly dead and all dead is the clearest description of token expiry I know:

- **Mostly dead:** the access token has expired, but the refresh token is still good. The castle returns `401`; the client quietly refreshes and retries. The user notices nothing.
- **All dead:** the refresh token has expired or been revoked, or the user's account has been disabled. There's nothing to bring back. Send the user to log in again.

A client that treats every `401` as all dead logs people out far too often. One that retries forever on a revoked refresh token hammers the authorization server. Handle both.

## What OpenID Connect adds: Inigo Montoya's story

OAuth on its own is about **authorization**: what an app may do. It says nothing standard about **who** the user is. OpenID Connect is a thin identity layer on top of the same flow: add the `openid` scope, and alongside the access token you get an **ID token**.

Identity is the whole of Inigo Montoya's story. For twenty years he does two things over and over. He introduces himself, always in the same words. And he asks strangers whether they have six fingers on their right hand. Those two habits are the two halves of OIDC: presenting an identity, and checking one.

### "Hello. My name is Inigo Montoya. You killed my father. Prepare to die."

Inigo rehearsed his introduction for twenty years, and it never changes shape. Every part of it does a job, and an ID token has the same parts:

```json
{
  "iss": "https://max.example",
  "sub": "248289761001",
  "aud": "six-fingered-man",
  "iat": 1797500400,
  "exp": 1797504000,
  "nonce": "n-0S6_WzA2Mj",
  "name": "Inigo Montoya"
}
```

- **"My name is Inigo Montoya"**: `sub`, a stable identifier for the user, and `name`, a friendly label to show on screen.
- **Who vouches for it**: `iss`, the issuer. Inigo vouches for himself, which is exactly what an ID token must *not* do. Here Max, the provider the client trusts, signs it.
- **"You killed my father"**: `aud`, the audience. The line is meant for one man, the six-fingered man. Said to Fezzik, it's nonsense. In a real login the audience is the client app the user is signing in to (Westley's `client_id` in the flow above); here, it's the man Inigo is talking to. An ID token is issued for one client, and any other client must reject it.
- **"Prepare to die"**: `exp` and `iat`. It's about now, not some time in the past.
- **This duel, not an old one**: `nonce`, the random value the client sent in step 2. Every login gets a fresh introduction. A token with someone else's nonce is a recording of a different duel being replayed.

The format is fixed so that every client can read it: a signed JWT with standard claims.

### The six-fingered sword: signing keys

The story starts before the introduction. Years earlier, the six-fingered man came to Inigo's father, Domingo Montoya, a swordmaker, and ordered a sword built for his hand. Domingo spent a year on it. The grip was made for six fingers, so it fits one hand and no other. When the man came back, he refused to pay what he'd agreed, killed Domingo, and left. Inigo kept the sword, and carries it for the next twenty years.

That sword is how ID tokens can be trusted. Signing uses a **key pair**:

- **The private key is the hand.** Only the provider has it, and it signs every ID token with it.
- **The public key is the sword.** It's made to match exactly one private key, and it can be handed to anyone. The provider publishes it at its `jwks_uri` (see JWKS below). Carrying it gives you no power to sign anything; it only lets you check whether a signature came from the matching hand.

So a client never needs a secret shared with the provider to trust an ID token. Like Inigo, it carries the sword, and checks every hand it meets against it.

### "You don't by any chance happen to have six fingers on your right hand?"

Inigo's other habit is the part most apps get wrong. He doesn't go by name. Count Rugen has a title, a castle and a prince to vouch for him. Inigo is looking for the one thing about the man that can't change: six fingers on his right hand.

That's how a client should identify users: **by `iss` plus `sub`**, not by name or email. Names are display labels. Emails get changed, get recycled, and at some providers aren't verified at all. "Same email, different provider, so it must be the same account" is a real and recurring account-takeover bug. Six fingers *on the right hand* is the pair: the `sub` only means something together with the `iss` that issued it.

And Inigo doesn't take anyone's word for it. When he asks the man in black, the man in black holds up his hand to show him. That's **validation**, and the client must do all of it before trusting anything in the token:

1. **Check the hand against the sword: verify the signature.** Use the provider's published public key (see JWKS below), and the algorithm you expect, not whatever the token header claims. Never accept `alg: none`.
2. **Check `iss`** is the issuer you expect.
3. **Check `aud`** contains your client ID: the introduction was meant for you.
4. **Check `exp`** hasn't passed.
5. **Check `nonce`** matches the one this session sent.

Five fingers is still a perfectly valid hand. A correctly signed ID token for someone else is a valid token for a different user: it is not the person you're looking for, and you mustn't link it to their account.

### "Go back to the beginning": discovery and keys

When the plan falls apart, Vizzini's instruction to Inigo is to go back to the beginning, and that's where Fezzik finds him. OIDC has a beginning every client can go back to:

- **Discovery.** Every provider publishes `/.well-known/openid-configuration`, a JSON document listing its `issuer`, `authorization_endpoint`, `token_endpoint`, `userinfo_endpoint`, `jwks_uri`, supported scopes and signing algorithms. Libraries read it, so you don't hard-code endpoints.
- **JWKS.** The `jwks_uri` points to the provider's public signing keys: its swords. Pick the key by the `kid` in the token header, cache them, and when you see a `kid` you don't recognise, go back to the beginning and fetch them again, because providers rotate keys.
- **The userinfo endpoint.** Call it with the access token to get more profile claims than the ID token carries.

I've written before about [GitHub Actions and AWS using OIDC](/2026/11/plan-on-pull-request-apply-on-merge-with-github-oidc.html). That's Inigo's check without a Buttercup: GitHub is the identity provider, the job gets a signed ID-token-style JWT, and AWS checks the signature, `iss`, `aud` and `sub` against a trust policy before issuing credentials. No consent screen, same rules: no six fingers, no credentials.

## "Inconceivable!": the classic mistakes

Vizzini keeps saying "Inconceivable!" about things that keep happening. Inigo's reply sums up most OAuth bugs: *you keep using that word, I do not think it means what you think it means.*

- **Using an access token as proof of identity.** "The user gave us a valid access token for their Google account, so they must be that user." That token might have been issued to a completely different app that the user signed into, and that app can now present it to you and log in as them. Access tokens prove authorization for an audience, not identity to you. Use an ID token whose `aud` is your client ID.
- **Sending ID tokens to APIs.** The ID token is for the client. APIs should accept access tokens issued for them.
- **Not validating tokens properly.** Skipping signature checks, accepting `alg: none`, trusting the algorithm in the token header instead of the one you expect, or not checking `aud` and `iss`.
- **Skipping PKCE because the app has a client secret.** Use both.
- **Using the implicit flow.** It returned tokens straight in the browser redirect. It's deprecated; use the code flow with PKCE.
- **Loose redirect URIs.** Wildcards and prefix matching turn the authorization server into an open redirect that hands out codes.
- **Missing or static `state`.** It has to be unpredictable and tied to the session.
- **Asking for every scope up front.** Ask for what you need, when you need it.
- **Long-lived access tokens because refreshing is fiddly.** That just makes every leak last longer.

## Machines without a Buttercup

When there's no user at all, such as a backend service calling another API, there's nobody to consent. The **client credentials** grant has the client authenticate directly to the token endpoint and get an access token for itself. No refresh token, no ID token, no redirects. Prefer a signed assertion or workload identity (like the GitHub OIDC example) over a shared client secret where you can.

## Glossary

| Character or scene | Concept |
|---|---|
| Buttercup | Resource owner (the user) |
| Westley | Client (the application) |
| Humperdinck's castle and its guards | Resource server (the API) and its token checks |
| Miracle Max | Authorization server / OpenID provider |
| Vizzini's poisoned cups | Giving an app your password (the password grant) |
| "Fill these with water" | A scope: one named, limited piece of access |
| "As you wish" | Consent to specific scopes |
| The Dread Pirate Roberts | Bearer access token: whoever holds the name has the power |
| Fezzik | Refresh token: long-lived, kept back, gets you moving again |
| Mostly dead / all dead | Expired access token with a valid refresh token / re-login needed |
| Inigo's introduction | ID token: who (`sub`), vouched for by whom (`iss`), for whom (`aud`), when (`exp`), this login (`nonce`) |
| "Do you have six fingers?" | Identify users by `iss` + `sub`, not name or email |
| The six-fingered sword | The provider's public key (JWKS): fits only its private key, safe to hand to anyone |
| Checking the hand against the sword | Validating the ID token: signature, `iss`, `aud`, `exp`, `nonce` |
| Rodents of Unusual Size | Authorization code interception, stopped by PKCE |
| Lightning sand | Loose redirect URIs |
| Flame spurts | CSRF and replay, stopped by `state` and `nonce` |
| "Go back to the beginning" | Discovery (`/.well-known/openid-configuration`) and refetching JWKS keys |
| "Inconceivable!" | Using an access token to log someone in |

If you only remember one thing: the access token is the Dread Pirate Roberts, meant for the castle, and says what may be done. The ID token is Inigo's introduction, meant for you, and says who someone is: check the hand before you believe it. Don't mix them up.
