---
# ============================================================================
#  YAZI AYARLARI (front matter) — "---" çizgilerini SİLME.
#  NOT: Önizleme konteynerinin saati UTC; date satırını günün erken bir
#       saatine koy (ör. 09:00 +0300) yoksa "gelecek tarih" sayılıp yayınlanmaz.
# ============================================================================

title: "Detecting NoSQL injection"   # Yazı başlığı (tırnak içinde)
description: "First lab in the NoSQL series: a MongoDB-backed category filter concatenates input into a server-side JavaScript expression. A single quote triggers a JS syntax error, and boolean probes confirm the injection before an always-true OR bypasses the filter entirely."   # Tek cümlelik özet; kartta ve Google'da görünür

date: 2026-12-03 01:00:00 +0300                  # Yayın tarihi (ileri tarih verirsen yazı yayınlanmaz)

categories: [Web Security]                       # _data/categories.yml içindeki alanlardan biri (renk buradan gelir)
tags: [portswigger, nosql-injection, mongodb, syntax-injection, burp-suite, apprentice]   # Serbest etiketler (küçük harf, boşluksuz)

platform: PortSwigger Web Security Academy       # Üst bilgide "Platform" olarak görünür
difficulty: Apprentice                           # Apprentice / Practitioner / Expert (renkli seviye rozeti)

# --- Kapak görseli ---------------------------------------------------------
# NoSQL injection yazıları kendi kategori kapağını paylaşır.
image:
  path: /posts/images/nosql-injection-cover.webp
  alt: "Detecting NoSQL injection — lab cover"

# --- Güncelleme tarihi (İSTEĞE BAĞLI) --------------------------------------
# last_modified_at: 2026-12-03 09:00:00 +0300
---

<!-- ==========================================================================
     NASIL DÜZENLERİM? (bu blok ekranda GÖRÜNMEZ, sadece sana not)

     Köşeli parantezli [...] yerleri kendi cümlelerinle (İngilizce) değiştir.

     BAŞLIK:  ## / ###    METİN: **kalın** *italik* `kod`    LİSTE: "- " / "1. "
     LİNK:    [metin](https://adres)      TUŞ: <kbd>Ctrl</kbd> + <kbd>R</kbd>
     GÖRSEL:  ![alt](/posts/images/nosql-detect-1.png "açıklama")
              - Yol /posts/images/... ile başlar; tırnaktaki metin alt açıklama olur
              - Dosya adlarına laba özel önek ver (nosql-detect-...), yoksa çakışır
              - DİKKAT: görsel açıklamasında "|" (pipe) KULLANMA; tablo sanılır
     KOD:     ```sql ... ```  (diller: http, bash, sql, text, javascript)
     KUTULAR: satır altına {: .note} / {: .tip} / {: .warn}
========================================================================== -->

## A new category: NoSQL injection

The SQL injection series is behind us, so this post opens a new front: **NoSQL injection**. NoSQL databases like MongoDB don't speak SQL — there's no `UNION`, no `SELECT`, no table grammar. Queries are **data structures** (JSON/BSON documents) and sometimes **JavaScript expressions** the database evaluates. That changes the shape of the attack, but not the root cause: untrusted input reaching the query engine unsanitised.

NoSQL injection comes in two broad flavours, and the PortSwigger labs split neatly along that line:

- **Syntax injection** — you break out of a string or query the same way you would in classic SQLi, injecting operators or code. *This lab.*
- **Operator injection** — you smuggle in NoSQL query operators (`$ne`, `$gt`, `$regex`, `$where`) to change the query's logic, typically by sending JSON instead of a plain string. *The next labs.*

This first lab is the gentlest: just **detect** that the input lands in a server-side **JavaScript** expression, and prove it by flipping the application's behaviour.

> Only test on systems you own or are explicitly authorised to test, such as PortSwigger Web Security Academy labs.
{: .warn}

## The lab

**Goal:** The product category filter is vulnerable to NoSQL injection. Exploit it to make the application return products it would normally hide — i.e. display all products regardless of the selected category.

![The lab start page](/posts/images/nosql-detect-lab.png "The Detecting NoSQL injection lab, not yet solved")

The injectable parameter is `category` in `GET /filter?category=Gifts`. Selecting a category normally returns just that category's products:

![The baseline category request in Burp](/posts/images/nosql-detect-baseline.png "GET /filter?category=Gifts returns 200 with the Gifts products — this is the injection point")

## Detection

### Step 1 — break the syntax with a quote

The classic first probe: append a single quote and see if it upsets the query. Send `category='`:

```http
GET /filter?category='
```

The response is an `Internal Server Error`, and crucially it leaks the engine:

```text
Command failed with error 139 (JSInterpreterFailure): 'SyntaxError:
unterminated string literal : functionExpressionParser@src/mongo/scripting/mozjs/mongohelpers.js:46:25'
on server 127.0.0.1:27017
```

![A single quote triggers a MongoDB JS interpreter error](/posts/images/nosql-detect-error.png "The lone quote causes a JSInterpreterFailure — the value is concatenated into a server-side JavaScript expression on MongoDB")

That message tells us a lot: this is **MongoDB** (port `27017`, `mongo/scripting/mozjs`), and our input is being pasted into a **JavaScript** string that the database evaluates. The stray quote left a string literal unterminated — exactly like a `'` breaking an SQL string, but in a JS context.

### Step 2 — balance the quote

If we're really inside a JS string, a *balanced* injection should run cleanly. Send `Gifts'+'` (the `+` concatenates two strings, so the expression stays valid):

```http
GET /filter?category=Gifts'+'
```

No error — `200 OK` with the normal product list. The syntax error is gone because the quotes are balanced, confirming we can write valid JavaScript inside the query.

![A balanced quote injection returns normally](/posts/images/nosql-detect-balanced.png "Gifts'+' keeps the JavaScript valid, so the response is a normal 200 — we control a JS expression")

### Step 3 — prove conditional behaviour with booleans

Detection isn't complete until we can change the result on demand. Inject a boolean expression using JavaScript's `&&` operator. A **false** condition returns nothing:

```http
GET /filter?category=Gifts' && 0 && 'x
```

![A false boolean condition returns no products](/posts/images/nosql-detect-false.png "Gifts' && 0 && 'x evaluates false — the response shrinks and no products are shown")

A **true** condition brings the products back:

```http
GET /filter?category=Gifts' && 1 && 'x
```

![A true boolean condition returns products](/posts/images/nosql-detect-true.png "Gifts' && 1 && 'x evaluates true — the products reappear, confirming our input is evaluated as code")

The response tracks the truth of our expression, so the input is genuinely being executed — injection confirmed.

## Exploitation — bypass the filter

To solve the lab, make the condition **always true** so the category restriction is meaningless. A JavaScript OR with a truthy value does it:

```http
GET /filter?category=Gifts'||1||'
```

The injected expression short-circuits to true for every product, so the filter returns the **entire** catalogue — products from categories we never selected:

![The always-true OR payload returns every product](/posts/images/nosql-detect-solve.png "An always-true OR condition bypasses the category filter and returns every product in the catalogue")

That bypass is the solve, and the lab registers it:

![Congratulations, the lab is solved](/posts/images/nosql-detect-solved.png "The banner confirms the lab is solved")

## Root cause

The application builds its MongoDB query by **concatenating the category string into a JavaScript expression** that the database then evaluates (via the `$where`-style JS engine shown in the error). Because our input is glued into live code, a `'` escapes the string and `||1||` injects logic:

```javascript
// Vulnerable: the category is pasted into a JS expression the DB evaluates
"this.category == '" + category + "' && this.released == true"
```

With `category = Gifts'||1||'`, that becomes `this.category == 'Gifts'||1||'' && …` — an always-true clause that defeats the category (and release) checks.

## Mitigation

- **Don't build queries from string concatenation.** Use the database driver's query objects with properly typed, bound values so input is data, never code.
- **Avoid server-side JavaScript evaluation** (`$where`, `mapReduce`, `$accumulator`). It turns a data store into a code interpreter; disable it unless you truly need it.
- **Validate and type-check input.** A category should match a known allow-list or a strict pattern — never flow verbatim into a query.
- **Return generic errors.** The verbose `JSInterpreterFailure` message handed us the engine, the port, and the injection context for free.

## Key takeaways

- NoSQL ≠ safe-from-injection. MongoDB can evaluate **server-side JavaScript**, and concatenated input lands in that code just like it lands in SQL.
- The detection methodology mirrors SQLi: break the syntax (`'`), balance it (`'+'`), then prove conditional behaviour with booleans — only here the operators are JavaScript's `&&` and `||`.
- A verbose error (`mongo/scripting/mozjs`, port `27017`) fingerprints the whole stack in one request.
- This is **syntax injection**; the next labs move to **operator injection** (`$ne`, `$regex`, `$where`) by sending JSON instead of a plain string.
