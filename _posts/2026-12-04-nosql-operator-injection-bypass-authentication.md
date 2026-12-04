---
# ============================================================================
#  YAZI AYARLARI (front matter) — "---" çizgilerini SİLME.
#  NOT: Önizleme konteynerinin saati UTC; date'i şu ANKİ UTC'den ÖNCE koy
#       (ör. yerel 10:00 +0300 = 07:00 UTC) yoksa "gelecek tarih" sayılıp yayınlanmaz.
# ============================================================================

title: "Exploiting NoSQL operator injection to bypass authentication"   # Yazı başlığı (tırnak içinde)
description: "Second NoSQL lab: the login sends JSON, so swapping a password string for a MongoDB operator object like {\"$ne\":\"\"} authenticates without a password, and {\"$regex\":\"admin.*\"} targets the admin account without knowing its username."   # Tek cümlelik özet; kartta ve Google'da görünür

date: 2026-12-04 10:00:00 +0300                  # Yayın tarihi (ileri tarih verirsen yazı yayınlanmaz)

categories: [Web Security]                       # _data/categories.yml içindeki alanlardan biri (renk buradan gelir)
tags: [portswigger, nosql-injection, mongodb, operator-injection, authentication-bypass, burp-suite, apprentice]   # Serbest etiketler (küçük harf, boşluksuz)

platform: PortSwigger Web Security Academy       # Üst bilgide "Platform" olarak görünür
difficulty: Apprentice                           # Apprentice / Practitioner / Expert (renkli seviye rozeti)

# --- Kapak görseli ---------------------------------------------------------
# NoSQL injection yazıları kendi kategori kapağını paylaşır.
image:
  path: /posts/images/nosql-injection-cover.webp
  alt: "Exploiting NoSQL operator injection to bypass authentication — lab cover"

# --- Güncelleme tarihi (İSTEĞE BAĞLI) --------------------------------------
# last_modified_at: 2026-12-04 10:00:00 +0300
---

<!-- ==========================================================================
     NASIL DÜZENLERİM? (bu blok ekranda GÖRÜNMEZ, sadece sana not)

     Köşeli parantezli [...] yerleri kendi cümlelerinle (İngilizce) değiştir.

     BAŞLIK:  ## / ###    METİN: **kalın** *italik* `kod`    LİSTE: "- " / "1. "
     LİNK:    [metin](https://adres)      TUŞ: <kbd>Ctrl</kbd> + <kbd>R</kbd>
     GÖRSEL:  ![alt](/posts/images/nosql-authbypass-1.png "açıklama")
              - Yol /posts/images/... ile başlar; tırnaktaki metin alt açıklama olur
              - Dosya adlarına laba özel önek ver (nosql-authbypass-...), yoksa çakışır
              - DİKKAT: görsel açıklamasında "|" (pipe) KULLANMA; tablo sanılır
     KOD:     ```json ... ```  (diller: http, bash, json, javascript, text)
     KUTULAR: satır altına {: .note} / {: .tip} / {: .warn}
========================================================================== -->

## Overview

The [first NoSQL lab](/blog/detecting-nosql-injection/) was **syntax injection** — breaking out of a string inside a server-side JavaScript expression. This one is the other flavour: **operator injection**. Instead of smuggling code into a string, we exploit the fact that the login sends **JSON**, and swap a plain string value for a **MongoDB operator object**.

That one change is deceptively powerful. MongoDB queries are documents, and operators like `$ne` (not equal), `$gt` (greater than) and `$regex` (pattern match) are just keys inside them. If the app drops our JSON straight into the query filter, we can turn `"password": "peter"` into `"password": {"$ne": ""}` — which stops meaning "the password is peter" and starts meaning "any record whose password isn't empty." Suddenly we're authenticating **without a password at all.**

> Only test on systems you own or are explicitly authorised to test, such as PortSwigger Web Security Academy labs.
{: .warn}

## The lab

**Goal:** The login is powered by MongoDB and is vulnerable to operator injection. Log in as the **administrator**. We're given our own account, `wiener:peter`, but we don't know the admin's username or password.

![The lab start page](/posts/images/nosql-authbypass-lab.png "The Exploiting NoSQL operator injection to bypass authentication lab, not yet solved")

The login page takes a username and password:

![The login form](/posts/images/nosql-authbypass-login.png "The login form — we know wiener:peter but need the administrator account")

## Recon — the login speaks JSON

Log in normally and capture the request. The body isn't form-encoded — it's **JSON**, and a successful login returns a `302` redirect to `/my-account`:

```http
POST /login
Content-Type: application/json

{"username":"wiener","password":"peter"}
```

![The baseline login request returns 302](/posts/images/nosql-authbypass-baseline.png "A valid login sends JSON and returns 302 Found with Location: /my-account?id=wiener")

{: .note}
> **Reading the result by status code.** A successful login here is a `302 Found` with `Location: /my-account?id=...`; a failed one would be a `200` showing the form again. So we never need to render the page — the `302` and the `id` in the `Location` header tell us *whether* we logged in and *as whom*. That's why every working payload below shows `302`, not `200`.

Because the body is JSON, any string value is a candidate for replacement with an **object** containing a query operator.

## Exploitation

### Step 1 — authenticate without the password

Replace the `username` value with `{"$ne": ""}` — "username not equal to empty," which matches any user. Keep the known password `peter`:

```json
{"username":{"$ne":""},"password":"peter"}
```

The query matches the one account whose password is `peter` — ours — and returns `302` as `wiener`:

![The $ne operator on username logs in as wiener](/posts/images/nosql-authbypass-ne.png "username set to an object with $ne matches any user; with password peter it logs in as wiener — 302")

`$regex` works the same way. `{"$regex":"wien.*"}` matches any username starting with `wien`:

```json
{"username":{"$regex":"wien.*"},"password":"peter"}
```

![The $regex operator on username also logs in as wiener](/posts/images/nosql-authbypass-regex-wiener.png "username with $regex wien.* also matches wiener — 302")

These confirm operator injection works. Now to drop the password entirely.

### Step 2 — don't over-match

The tempting move is to put `{"$ne":""}` on **both** fields — any username, any password. But that matches **every** user at once, and the app expects exactly one record:

```json
{"username":{"$ne":""},"password":{"$ne":""}}
```

![Injecting $ne on both fields errors with too many records](/posts/images/nosql-authbypass-error.png "An operator on both username and password matches every user, so the app errors: Query returned unexpected number of records")

The response is `500 Internal Server Error — Query returned unexpected number of records`. Useful detail: it tells us the login expects a **single** match, so we need to narrow the username to just the admin.

### Step 3 — target the administrator

We don't know the admin's exact username, but it almost certainly starts with `admin`. Use `$regex` to match that prefix, and `$ne` on the password so we don't need to know it:

```json
{"username":{"$regex":"admin.*"},"password":{"$ne":""}}
```

That matches exactly one account — the administrator — and logs us in with `302`:

![The admin regex payload logs in as the administrator](/posts/images/nosql-authbypass-admin.png "username $regex admin.* plus password $ne matches the single admin account and returns 302")

Following the redirect lands on the admin's **My Account** page, and the lab is solved:

![Congratulations, the lab is solved](/posts/images/nosql-authbypass-solved.png "Logged in as the administrator account (username randomised per instance) — the lab is solved")

{: .tip}
> The admin username turned out to be randomised (something like `admin` + a random suffix), which is exactly *why* `$regex:"admin.*"` is the right tool — you match the account by its known prefix without ever learning the full name. On a reset the suffix changes, but `admin.*` still finds it.

## Root cause

The application takes the parsed JSON body and passes its fields **straight into the MongoDB query filter**:

```javascript
// Vulnerable: user-controlled JSON becomes the query filter
db.users.findOne({ username: input.username, password: input.password });
```

When `input.username` is the string `"wiener"`, the filter is a normal equality check. But when it's the object `{"$ne":""}`, MongoDB interprets `$ne` as an **operator**, not data — so the attacker controls the query's logic, not just its values. The app never checks that `username` and `password` are supposed to be *strings*.

## Mitigation

- **Type-check and validate input.** A username and password must be **strings**; reject anything that parses as an object or array before it reaches the query. This single check defeats operator injection.
- **Use schema validation** (JSON Schema, Mongoose strict schemas) so fields can only hold their declared types.
- **Never pass raw request objects into query filters.** Build the filter explicitly from validated scalar values.
- **Return generic errors.** `Query returned unexpected number of records` quietly confirmed the injection and the single-record assumption.

## Key takeaways

- **Operator injection** swaps a JSON string for an object like `{"$ne":""}` or `{"$regex":"..."}`, changing the query's *logic* rather than injecting into a string.
- `password: {"$ne":""}` authenticates **without knowing the password** — it just asserts a password exists.
- `username: {"$regex":"admin.*"}` targets a user by prefix, so a **randomised** admin username is no obstacle.
- An operator on *every* field over-matches; the `Query returned unexpected number of records` error is the cue to narrow down to one record.
- `302` (with the `Location` header) is the success signal — read status codes, don't render pages.
- The fix is boringly effective: **validate that string fields are strings.**
