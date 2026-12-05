---
# ============================================================================
#  YAZI AYARLARI (front matter) — "---" çizgilerini SİLME.
#  NOT: Önizleme konteynerinin saati UTC; date'i şu ANKİ UTC'den ÖNCE koy
#       (ör. yerel 17:00 +0300 = 14:00 UTC) yoksa "gelecek tarih" sayılıp yayınlanmaz.
# ============================================================================

title: "Exploiting NoSQL injection to extract data"   # Yazı başlığı (tırnak içinde)
description: "Third NoSQL lab: a vulnerable user-lookup endpoint runs a MongoDB $where JavaScript clause. Boolean conditions turn it into an oracle, and this.password[i] extraction with Burp Intruder reads the administrator password one character at a time."   # Tek cümlelik özet; kartta ve Google'da görünür

date: 2026-12-05 17:00:00 +0300                  # Yayın tarihi (ileri tarih verirsen yazı yayınlanmaz)

categories: [Web Security]                       # _data/categories.yml içindeki alanlardan biri (renk buradan gelir)
tags: [portswigger, nosql-injection, mongodb, where-clause, data-extraction, burp-suite, intruder, practitioner]   # Serbest etiketler (küçük harf, boşluksuz)

platform: PortSwigger Web Security Academy       # Üst bilgide "Platform" olarak görünür
difficulty: Practitioner                         # Apprentice / Practitioner / Expert (renkli seviye rozeti)

# --- Kapak görseli ---------------------------------------------------------
# NoSQL injection yazıları kendi kategori kapağını paylaşır.
image:
  path: /posts/images/nosql-injection-cover.webp
  alt: "Exploiting NoSQL injection to extract data — lab cover"

# --- Güncelleme tarihi (İSTEĞE BAĞLI) --------------------------------------
# last_modified_at: 2026-12-05 17:00:00 +0300
---

<!-- ==========================================================================
     NASIL DÜZENLERİM? (bu blok ekranda GÖRÜNMEZ, sadece sana not)

     Köşeli parantezli [...] yerleri kendi cümlelerinle (İngilizce) değiştir.

     BAŞLIK:  ## / ###    METİN: **kalın** *italik* `kod`    LİSTE: "- " / "1. "
     LİNK:    [metin](https://adres)      TUŞ: <kbd>Ctrl</kbd> + <kbd>R</kbd>
     GÖRSEL:  ![alt](/posts/images/nosql-extract-1.png "açıklama")
              - Yol /posts/images/... ile başlar; tırnaktaki metin alt açıklama olur
              - Dosya adlarına laba özel önek ver (nosql-extract-...), yoksa çakışır
              - DİKKAT: görsel açıklamasında "|" (pipe) KULLANMA; tablo sanılır
     KOD:     ```json ... ```  (diller: http, bash, json, javascript, text)
     KUTULAR: satır altına {: .note} / {: .tip} / {: .warn}
========================================================================== -->

## Overview

The first two NoSQL labs were quick: detect an injection, then flip a login. This one is the real blind-extraction grind, and it mirrors the blind SQLi labs closely — only the query language is **JavaScript**.

The vulnerable endpoint runs a MongoDB **`$where` clause**, which lets the database filter records by evaluating a JavaScript expression per document. Our input is concatenated into that expression, so we can inject JS: compare values, read object properties like `this.password`, and index into strings with `this.password[i]`. There's no data reflected back directly, but the endpoint behaves differently when our condition is true versus false — a classic **boolean oracle**. Wire that oracle to Burp Intruder and the administrator's password falls out one character at a time.

> Only test on systems you own or are explicitly authorised to test, such as PortSwigger Web Security Academy labs.
{: .warn}

## The lab

**Goal:** The user-lookup feature is vulnerable to NoSQL injection. Extract the **administrator's password** and log in. We start with our own account, `wiener:peter`.

![The lab start page](/posts/images/nosql-extract-lab.png "The Exploiting NoSQL injection to extract data lab, not yet solved")

## Finding the injection point

Logged in as `wiener`, the account page calls a lookup endpoint that returns the user's details as JSON:

```http
GET /user/lookup?user=wiener
```

```json
{"username":"wiener","email":"wiener@normal-user.net","role":"user"}
```

![The user lookup endpoint returns JSON](/posts/images/nosql-extract-lookup.png "GET /user/lookup?user=wiener returns the account's username, email and role — the injectable endpoint")

Send it to Repeater and break it with a single quote:

```http
GET /user/lookup?user='
```

The response turns into an error, so the `user` value is being parsed as part of a query:

![A single quote causes an error](/posts/images/nosql-extract-error.png "user=' returns There was an error getting user details — the parameter is injectable")

A **balanced** injection runs cleanly again (`wiener'+'` concatenates to `wiener`), confirming we're inside a JavaScript string:

![A balanced quote returns normally](/posts/images/nosql-extract-balanced.png "wiener'+' keeps the JavaScript valid and returns wiener's details normally")

## Building the boolean oracle

Inject a JavaScript condition after the username. A **false** condition makes the lookup fail with `Could not find user`:

```javascript
wiener' && '1'=='2
```

![A false condition returns Could not find user](/posts/images/nosql-extract-false.png "wiener' && '1'=='2 is false, so the endpoint returns Could not find user")

A **true** condition returns the user as normal:

```javascript
wiener' && '1'=='1
```

![A true condition returns the user](/posts/images/nosql-extract-true.png "wiener' && '1'=='1 is true, so wiener's details come back — we have a boolean oracle")

User found = **true**, "Could not find user" = **false**. Now point the oracle at the `administrator` account and read its properties with `this.`.

## Exploitation

### Step 1 — find the password length

The `$where` clause runs JavaScript against each record, so `this.password` is the current user's password. Test its length, using a trailing `|| 'a'=='b'` to keep the injected expression valid. First a loose bound that's true:

```javascript
administrator' && this.password.length < 30 || 'a'=='b
```

![The admin record with a length under 30](/posts/images/nosql-extract-admin-len30.png "administrator with this.password.length under 30 returns the admin record, confirming the property is readable")

Then binary-search the exact length. Under 9 is still true:

![Length under 9 is true](/posts/images/nosql-extract-len9.png "this.password.length under 9 returns the admin record — true")

Under 8 is false, so the password is exactly **8 characters**:

![Length under 8 is false](/posts/images/nosql-extract-len8.png "this.password.length under 8 returns Could not find user — false, so the length is 8")

### Step 2 — extract the password with Burp Intruder

To read each character, index into the password string and compare it to a guess:

```javascript
administrator' && this.password[0]=='a
```

Send the request to Intruder and choose a **Cluster bomb** attack with two payload positions — the character **index** and the **guessed character**:

```http
GET /user/lookup?user=administrator' && this.password[§0§]=='§a§
```

Payload set 1 is the index, `0` to `7` (the length we found):

![Intruder cluster bomb with the index payload set](/posts/images/nosql-extract-intruder-index.png "Cluster bomb position 1 is the character index, a simple list from 0 to 7")

Payload set 2 is the character guess, `a` to `z`:

![Intruder cluster bomb with the character payload set](/posts/images/nosql-extract-intruder-chars.png "Cluster bomb position 2 is the guessed character, a to z")

Run it and **sort by response length**. The longer responses (the full admin JSON) are the hits; the short ones are `Could not find user`. Reading the winning character at each index in order spells the password — here `gqaqctkb`:

![Sorting Intruder results by length reveals each character](/posts/images/nosql-extract-results.png "The longer responses flag the correct character at each index, assembling to gqaqctkb")

{: .tip}
> Sort by **Length** (or grep for the username in the body) rather than status code — every response here is `200`. Use an `a`–`z` `0`–`9` list to be safe; this instance's password happened to be all lowercase letters.

### Step 3 — log in

Log in as `administrator` with the extracted password `gqaqctkb`. The account page confirms the admin role, and the lab is solved:

![Congratulations, the lab is solved](/posts/images/nosql-extract-solved.png "Logged in as administrator (role: administrator) — the lab is solved")

## Root cause

The lookup builds a MongoDB **`$where`** filter by concatenating the `user` parameter into a JavaScript string the database then executes per record:

```javascript
// Vulnerable: user input concatenated into a $where JavaScript expression
{ "$where": "this.username == '" + user + "'" }
```

`$where` is effectively `eval()` inside the database. Our input isn't just data in a filter — it's **code**. That lets us append `&&`/`||` conditions, call `.length`, and index `this.password[i]`, turning a lookup into a character-by-character read of any field on any record.

## Mitigation

- **Never use `$where` (or `mapReduce`, `$accumulator`) with user input.** Express filters as plain query documents — `{ username: user }` — so input is data, not executable JavaScript.
- **Parameterise and type-check.** The `user` value should be a bounded string compared for equality, never spliced into an expression.
- **Disable server-side JavaScript** in MongoDB (`security.javascriptEnabled: false`) unless you genuinely need it.
- **Return generic errors.** The `Could not find user` vs normal-result distinction is precisely what powered the oracle.

## Key takeaways

- A MongoDB **`$where`** clause runs JavaScript, so concatenated input becomes injectable **code** — read object properties with `this.password` and index strings with `this.password[i]`.
- Build a **boolean oracle** from the true/false difference (`user found` vs `Could not find user`), exactly like blind SQLi.
- Find the length with a binary search on `this.password.length`, then brute-force each position with a **Cluster bomb** (index × character) and **sort by response length**.
- The fix is to abandon `$where` for plain query documents and disable server-side JS — don't let a database evaluate attacker-controlled code.
