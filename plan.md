# Briar Security Fixes - LLM Prompt

Apply the following fixes to the Briar codebase (repo: https://code.briarproject.org/briar/briar.git). Each item includes the exact file, relevant lines, and precise change needed.

## 1. H2 Database: bump version

**File:** `bramble-core/build.gradle`
**Line:** 10
**Current:** `implementation 'com.h2database:h2:1.4.192'`
**Change:** `implementation 'com.h2database:h2:2.2.224'`
**Note:** H2 1.4.192 has CVE-2022-23221 (RCE via JDBC URL). H2 2.x requires Java 8+. Also update `H2Database.java` syntax if needed (H2 2.x removed some deprecated features).

## 2. H2Database: update connection URL for H2 2.x

**File:** `bramble-core/src/main/java/org/briarproject/bramble/db/H2Database.java`
**Line:** 38
**Current:** `url = "jdbc:h2:split:" + path + ";CIPHER=AES;MULTI_THREADED=1" + ";WRITE_DELAY=0";`
**Change:** H2 2.x removed `MULTI_THREADED=1`, use `DB_CLOSE_DELAY=-1` instead. Also `CIPHER=AES` works but verify syntax. New URL pattern: `"jdbc:h2:split:" + path + ";CIPHER=AES;DB_CLOSE_DELAY=-1"`
**Note:** Test `SHUTDOWN COMPACT` still works in H2 2.x (it does, just renamed `SHUTDOWN DEFRAG`).

## 3. Jackson: bump minor version

**File:** `build.gradle` (root)
**Line:** 16
**Current:** `jackson_version = "2.13.4"`
**Change:** `jackson_version = "2.13.4.2"`
**Note:** Patches CVE-2022-42003, CVE-2022-42004 (DoS via deep object trees).

## 4. Bouncy Castle Android: bump version

**File:** `briar-android/build.gradle`
**Line:** N/A — check dependencies for `bcprov-jdk15on`
**Current:** likely `bcprov-jdk15on:1.68` (inherited from somewhere)
**Change:** bump `bcprov-jdk15on` to `1.77` or match core version `1.82`.
**Note:** CVE-2023-33201 affects 1.68 (timing attack on RSA). Verify Briar doesn't use RSA directly.

## 5. curve25519-java: upgrade

**File:** `bramble-core/build.gradle`
**Line:** 13
**Current:** `implementation 'org.whispersystems:curve25519-java:0.5.0'`
**Change:** Replace with `com.google.crypto:tink:1.14.0` (uses native Curve25519) OR `org.whispersystems:curve25519-java:0.5.2` if still available.
**Note:** 0.5.0 is from 2016. Signal's implementation is now part of libsignal-client. Verify `CryptoComponentImpl.java` imports and adapt `Curve25519` usage accordingly.

## 6. EdDSA: bump version

**File:** `bramble-core/build.gradle`
**Line:** 14
**Current:** `implementation 'net.i2p.crypto:eddsa:0.2.0'`
**Change:** `implementation 'net.i2p.crypto:eddsa:0.3.0'`
**Note:** 0.2.0 has CVE-2017-9526 (non-canonical public keys accepted).

## 7. Jetty: bump version (headless dependency)

**File:** `build.gradle` (root)
**Line:** N/A — Jetty version is indirect via Javalin
**Current:** Jetty 9.4.20 (pulled by Javalin 3.5.0)
**Change:** Option A: Upgrade Javalin to 5.x which uses Jetty 11+. Option B: Override Jetty in `briar-headless/build.gradle`:
```groovy
implementation('io.javalin:javalin:3.5.0') {
    exclude group: 'org.eclipse.jetty'
}
implementation 'org.eclipse.jetty:jetty-server:9.4.56.v20240826'
implementation 'org.eclipse.jetty:jetty-servlet:9.4.56.v20240826'
// etc for all jetty modules needed
```
**Note:** CVEs: CVE-2021-28165, CVE-2021-34429, CVE-2022-2048, CVE-2023-4019 in Jetty 9.4.20.

## 8. Jsoup: bump version

**File:** `build.gradle` (root)
**Line:** 18
**Current:** `jsoup_version = '1.15.3'`
**Change:** `jsoup_version = '1.15.4'`
**Note:** CVE-2022-36033 in 1.15.3 (XSS via crafted HTML).

## 9. nanohttpd: bump or remove

**File:** `bramble-core/build.gradle`
**Line:** N/A — check where it's used
**Current:** `implementation 'org.nanohttpd:nanohttpd:2.3.1'` (in `briar-android/build.gradle`)
**Change:** bump to `2.3.2` or remove if only used in debug/dev.
**Note:** CVE-2023-3395 (SSRF) in 2.3.1.

## 10. WebSocket auth: add rate limiting

**File:** `briar-headless/src/main/java/org/briarproject/briar/headless/Router.kt`
**Line:** ~82-90 (ws.onMessage block)
**Current:** No rate limiting on WebSocket auth attempts.
**Change:** Add a rate limiter per IP before the token check. Example pattern:
```kotlin
private val authAttempts = mutableMapOf<String, MutableList<Long>>()

private fun isRateLimited(ip: String): Boolean {
    val now = System.currentTimeMillis()
    val attempts = authAttempts.getOrPut(ip) { mutableListOf() }
    attempts.removeAll { now - it > 60000 }
    if (attempts.size >= 5) return true
    attempts.add(now)
    return false
}
```
Use before: `if (ctx.message() == authToken && !webSocketController.sessions.contains(ctx))`

## 11. WS auth: make close reason less informative

**File:** `Router.kt`
**Line:** ~89
**Current:** `session.close(1008, "Invalid Authentication Token")`
**Change:** `session.close(1008, "")`
**Note:** Leaks that it's an auth mechanism.

## 12. auth_token file permissions

**File:** `briar-headless/src/main/java/org/briarproject/briar/headless/Main.kt`
**Line:** ~80-84 (getOrCreateAuthToken)
**Current:** Uses `tokenFile.writeText(authToken)` — inherits umask.
**Change:** After writing, set file permissions to 0600 (owner read/write only). On Linux:
```kotlin
if (isLinux() || isMac()) {
    setPosixFilePermissions(tokenFile.toPath(), setOf(
        PosixFilePermission.OWNER_READ,
        PosixFilePermission.OWNER_WRITE
    ))
}
```

## 13. chooseEphemeralPort: use SecureRandom

**File:** `bramble-core/src/main/java/org/briarproject/bramble/plugin/tcp/TcpPlugin.java`
**Line:** ~160
**Current:** `return 32768 + (int) (Math.random() * 32768);`
**Change:**
```java
private final SecureRandom secureRandom = new SecureRandom();
// ...
return 32768 + secureRandom.nextInt(32768);
```
Import `java.security.SecureRandom`.

## 14. witness.gradle: update hashes

**File:** `bramble-core/witness.gradle`, `briar-core/witness.gradle`, etc.
**Note:** After updating any dependency versions, regenerate all SHA-256 hashes in the witness.gradle files. Run `./gradlew clean assemble` then update hashes manually or use the gradle-witness plugin's verification helper.

## Files NOT to touch (no vulnerabilities found, correct implementation):

- `bramble-core/src/main/java/org/briarproject/bramble/crypto/XSalsa20Poly1305AuthenticatedCipher.java` — correct constant-time MAC comparison
- `bramble-core/src/main/java/org/briarproject/bramble/db/JdbcDatabase.java` — correct PreparedStatement usage, no SQL injection
- `bramble-core/src/main/java/org/briarproject/bramble/crypto/CryptoComponentImpl.java` — correct SecureRandom usage
- All witness.gradle — correct dependency pinning (update hashes only when deps change)

## Build validation checklist:
1. `./gradlew :bramble-core:build` passes
2. `./gradlew :briar-headless:build` passes
3. `./gradlew :bramble-api:build` passes
4. witness.gradle hashes match downloaded JARs
5. All existing unit tests pass

