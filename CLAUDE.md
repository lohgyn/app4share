# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An internal **over-the-air (OTA) app distribution portal** for Sun Life Malaysia in-house apps: an admin uploads a `.ipa` (iOS) or `.apk` (Android) file, the server extracts its metadata, stores the binary on disk, and serves it back to iPhones/iPads via an `itms-services://` install manifest and a QR code, and to Android devices via a direct download link.

Spring Boot 3.1.2 / Java 17, **WAR packaging** with embedded Tomcat `provided` (`App4ShareApplication extends SpringBootServletInitializer`, so it can be deployed to an external container too). Server-side rendered Thymeleaf + Bootstrap 5. Listens on port 9999 with context path `/app4share` (see `application.yaml`).

## Commands

```bash
mvn clean install          # build + test
mvn spring-boot:run        # run locally -> http://localhost:9999/app4share
mvn test                   # all tests
mvn test -Dtest=App4ShareApplicationTests   # single test class
mvn package                # -> target/app4share.war (build finalName is app4share)
```

Maven wrapper is present (`mvnw` / `mvnw.cmd`, Maven 3.8.6). CI (`.github/workflows/maven.yml`) runs `mvn -B package` on JDK 17 Temurin for pushes/PRs to `main`; Dependabot bumps Maven deps weekly.

Default seeded credentials: `adminuser` / `adminuser1$`.

## Architecture

### Two parallel pipelines

`IpaController`/`IpaServiceImpl` and `ApkController`/`ApkServiceImpl` are deliberately mirrored — same endpoint shapes (`GET /ipa`, `GET /ipa/{fileUuid}`, `/icon`, `/{fileName:.+}` download, `/qr-code`, `POST` upload, `POST /release-notes`, `DELETE`), same housekeeping, same error handling. Changes to one usually need the other.

They share:
- **`FileService`** — an interface of `default` methods (`transferMultipartFileTo`, `moveFileTo`, `writeToFile`, `deleteFile`, `deleteAllFiles`) used as the file-IO layer; both impls inherit it.
- **`AppFile`** (`@MappedSuperclass`, extends `BaseEntity`) — `fileUuid`, `appName`, `iconName`, `base64Icon`, `base64ReleaseNotes` (both `TEXT` columns), `fileSize`, and a `@Transient downloadUri`.
- **`ApkService`/`IpaService` interfaces** declare the same contract; `getFilePath(uuid, fileName)` is how controllers resolve a download path.

### Storage layout and the fileUuid convention

A random UUID is generated **as the upload folder name**, and that folder name *is* the persisted `fileUuid`:

```
files/ipa/<fileUuid>/<appName>.ipa   +   files/ipa/<fileUuid>/info.plist
files/apk/<fileUuid>/<appName>.apk
```

The upload lands as `binary.ipa`/`binary.apk` in a fresh UUID folder, is parsed in place, then moved to `<appName>.<ext>` inside the same folder (temp deleted after for IPA). Paths are relative to the working directory (`files/` and `*.db` are gitignored). `app.ipa.upload-path` / `app.apk.upload-path` configure the roots.

### IPA upload flow (`IpaServiceImpl`)

1. Transfer to temp, then `java.util.zip.ZipFile` the archive looking for `*.app/Info.plist` **and** `*.app/embedded.mobileprovision` — both must be found (`readCount >= 2`) or `InvalidIPAFileException` is thrown.
2. Parse both with dd-plist (`PropertyListParser`). Known keys map to typed columns; **every** key of both dictionaries is additionally flattened into `IpaAppInfo` / `IpaProvisionInfo` rows (`PlistInfo` mapped superclass: `info_key`, `info_value_type`, `info_value`) by `readNSObjectIntoList`, which reflectively instantiates the target class and recurses through nested `NSDictionary`/`NSArray`. These power the "Full Metadata" panels on the detail page.
3. Icon: `CFBundleIcons` → `CFBundlePrimaryIcon` → last entry of `CFBundleIconFiles`, located in the zip by name, then converted from Apple's CgBI format by `util/ipng/IPngConverter` (vendored from [viphe/ipng-converter](https://github.com/viphe/ipng-converter), needs jzlib) and base64-stored.
4. Move the binary, generate `info.plist` from `PLIST_TEMPLATE` (the OTA manifest), delete the temp.

The install URI is **never persisted** — `downloadUri` is computed on every read from `app.uri`: `ITMS_SERVICE_URI_TEMPLATE` = `itms-services://?action=download-manifest&url=<appUri>/ipa/<fileUuid>/info.plist`. `app.uri` therefore has to be the externally reachable base URL or generated links/QR codes point at the wrong host.

Release notes are an uploaded markdown file stored base64-encoded in the DB and rendered client-side (`atob` + `showdown`) on the detail page.

### APK upload flow (`ApkServiceImpl`)

Uses **apktool-lib** directly (not the CLI): `ResourcesDecoder` with `Config.FORCE_DECODE_MANIFEST_FULL` and `analysisMode = true` decodes `AndroidManifest.xml` into the upload folder, which is then SAX-parsed by `handler/xml/AndroidManifestXMLHandler` into `model/xml/androidmanifest/*`. The app's display name is a `@string/...` reference resolved by scanning `values/strings.xml` in the resource table; the icon resource is decoded through `ResFileDecoder` into `<fileUuid>/icons/` and the largest PNG is base64-stored.

### Housekeeping

On successful upload the **controller** calls `housekeepOldIpaFile(bundleId)` / `housekeepOldApkFile(appPackage)` (guarded by `StringUtils.hasLength`): keeps the newest **5** rows by `findAllBy…OrderByIdDesc`, deletes the remainder (files on disk via `deleteAllFiles`, then DB rows).

### Security

- `SpringSecurityConfiguration`: form login at `/sign-in` (GET renders the page, same URL is the processing URL), logout at `/sign-out`; only `/profile` is authenticated, everything else is `permitAll` (browsing/listing is open; writes are role-gated).
- Method security via `@EnableMethodSecurity(prePostEnabled = true)` — `@PreAuthorize("hasRole('ROLE_ADMIN')")` on every upload / delete / release-notes POST. Note the role name stored in DB includes the `ROLE_` prefix.
- `UserAccount` **implements `UserDetails`** (authorities from `Role` names), so `authentication.getPrincipal()` is the entity itself — this is how the profile page reads `darkMode` (rendered into `data-bs-theme` in `fragments/layout/base.html`).
- `InitializeAdminUserConfiguration` (`InitializingBean`) seeds `ROLE_ADMIN` and `app.auth.username` with the BCrypt hash from `app.auth.secret` **only if no user with that username exists** — the hash in `application.yaml` must be re-encoded when the password changes.
- Password changes go through `UserDetailsPasswordServiceImpl` so the new hash is persisted.

### Frontend

Pages decorate `fragments/layout/container-lg` → `fragments/layout/base` (Thymeleaf Layout Dialect; pages supply `layout:fragment="content"` and optionally `stylesheet`/`script`). Layout references are written with Windows separators (`~{fragments\layout\base}`), which only resolves as-is on Windows. Bootstrap tables are configured entirely by `data-*` attributes with custom formatters in `static/js/table-utils.js`. Reusable UI lives in parameterized fragments: `fragments/bootstrap-icons` (one fragment per icon, called as `bi-trash('24','24')`), `fragments/bootstrap-modals` (`delete-confirmation-modal`, `info-modal`), `fragments/bootstrap-toasts` (`error-toast`) — the list pages `th:replace` them and wire them up with inline vanilla JS that authenticates via the CSRF meta tags `base.html` emits. Admin-only UI is gated with `sec:authorize="hasRole('ROLE_ADMIN')"`.

### Persistence and environments

- **Dev/default:** file-based H2 at `./h2-db`, H2 console enabled, `ddl-auto: create` — the schema is **dropped and recreated on every startup**, so DB rows do not survive a restart even though `files/` does.
- **Production:** SQL Server (`mssql-jdbc`, `database-platform` switched via profile); `src/main/resources/schema/dbo.*.Table.sql` are the hand-maintained DDL scripts for `SLM_APP4SHARE`, and `dbo.init.sql` seeds the admin user/role. Keep these in sync when adding or renaming entity columns.

## Gotchas

- Exceptions carry a user-facing message (`getReason()`) that controllers surface as a flash `error` attribute and redirect back to the list page; `AppErrorController implements ErrorController` renders `error.html` from the request's status code. Add new failure modes to both the controller `@ExceptionHandler` and the templates.
- `InvalidApkFileException` / `InvalidIPAFileException` / `NotFoundException` live in `exception/`; `BadRequestException` wraps QR/Tika failures; `PasswordException` is for profile changes.
- Download endpoints sniff the media type with `TikaServiceImpl` (Tika `DefaultDetector`) rather than trusting the extension — the IPA controller special-cases `…plist` to `application/xml`.
- Multipart limits are 500MB (`spring.servlet.multipart`).
- Logging convention in the services is `logger.error("{} {} {}", ex.getStackTrace()[0], ex.getClass(), ex.getMessage())` (`ERROR_FORMAT`).