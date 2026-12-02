# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/
spec/v2.0.0.html).

## [0.0.18] - 2026-12-02
WEED-42069 — Point Rails project CLAUDE.md files at the shared agent rules
### Changed
- `CLAUDE.md`: fetch the owner's shared rules from `awoo452/rails-agent` on GitHub.

## [0.0.17] - 2026-11-20
PM-193 — One version-bump pull request per repo from its Dependabot branches
### Changed
- `Gemfile.lock`: `bootsnap` 1.23.0 to 1.24.6.
- `Gemfile.lock`: `brakeman` 8.1.0 to 8.1.1. The publish gate refuses a push while Brakeman is not the latest version.
- `Gemfile`: requires Ruby 4.0.10.
- `.ruby-version`: Ruby 4.0.2 to 4.0.10.
- `Gemfile.lock`: locks Ruby 4.0.10. Brakeman refuses the publish on Ruby 4.0.2 (CVE-2026-132825).

## [0.0.16] - 2026-11-18
PM-061 — Rails 8.1.4.1 security bump in every app
### Fixed
- `Gemfile.lock`: Rails 8.1.4.1 clears Action Dispatch RemoteIp spoofing (GHSA-2gff-2mmg-m73p).
- `Gemfile.lock`: rails-html-sanitizer 1.7.2, loofah 2.25.3, and nokogiri 1.19.7, which Rails 8.1.4.1 requires.
- `Gemfile.lock`: puma 8.1.2 clears five worker hang and exhaustion advisories (GHSA-jm4r-w4xx-qxw7, GHSA-m5xw-3hrw-qcmf, GHSA-rf6g-xhmp-gm7v, GHSA-x646-wp7c-h9mg, GHSA-xw3h-pgr9-3vg7).
- `Gemfile.lock`: puma 8.1.2 clears pumactl TLS identity and cipher-filter advisories (GHSA-86xc-wrr9-xmmq, GHSA-r885-m39c-939g).
- `Gemfile.lock`: msgpack 1.8.7 clears uncapped JRuby header allocations (CVE-2026-126366).
- `Gemfile.lock`: addressable 2.9.2 clears template ReDoS and misleading-host advisories.
- `Gemfile.lock`: crass 1.0.8 clears the CSS sanitizer bypass (GHSA-pq4g-8rxf-4g29).
- `Gemfile.lock`: json 2.21.2 clears the parser use-after-free (CVE-2026-71847).
- `Gemfile.lock`: mail 2.9.1 clears encoded-word address spoofing (GHSA-mvxr-6m87-mv2q).
- `Gemfile.lock`: rack 3.2.8 clears multipart memory exhaustion and host/path bypasses.
- `Gemfile.lock`: rubocop 1.92.3 no longer needs mcp, clearing its SSRF advisory (GHSA-4m5j-jjfc-97gx).
- `Gemfile.lock`: brakeman 8.1.0 satisfies the scanner's required latest release.
### Added
- `Gemfile.lock`: the aarch64-linux platform, for the Raspberry Pi development machines.
- `Gemfile.lock`: aarch64 nokogiri and pg binaries for that platform.
### Removed
- `Gemfile.lock`: mcp, json_schemer, hana, and simpleidn, which only the old rubocop needed.
### Changed
- `.github/workflows/ci.yml`: every job runs on Ubuntu 24.04; ubuntu-latest has no Ruby 4.0.2.
- `.github/workflows/ci.yml`: every job has a time limit.
- `.github/workflows/ci.yml`: checkout v7 and cache v6.
- `.github/workflows/ci.yml`: the gem scan runs `bin/bundler-audit check --update`.

## [0.0.15] - 2026-09-11
### Added
- `CLAUDE.md`: points agents at the Rails Playbook, lists the rules broken most often, and says which of the playbook's `hosting/` notes apply here.
- `AGENTS.md`: sends Codex and other agents to `CLAUDE.md`.

## [0.0.14] - 2026-07-20
### Security
- Ran `bundler-audit`, which was failing in CI on `main` — none of these had open dependabot PRs (transitive/indirect dependencies aren't covered by the scheduled version-update config the same way direct Gemfile gems are). Bumped: `crass` 1.0.6 → 1.0.7 (four CSS-parsing DoS advisories), `loofah` 2.25.1 → 2.25.2, `rails-html-sanitizer` 1.7.0 → 1.7.1 (possible XSS), `mcp` 0.10.0 → 0.25.0 (five advisories: memory exhaustion, session poisoning, DNS-rebinding; pulled in a `json_schemer`/`hana`/`simpleidn` dependency swap from mcp's own upstream, replacing `json-schema`), `websocket-driver` 0.8.0 → 0.8.2 (four advisories), `concurrent-ruby` 1.3.7 → 1.3.8, `msgpack` 1.8.0 → 1.8.3 (use-after-free), `json` 2.19.3 → 2.21.1, `erb` 6.0.4 → 6.0.6 (deserialization guard bypass). `addressable`, `net-imap`, `nokogiri`, `rack`, and `rack-session` were already at safe versions from an earlier round. All transitive, no direct Gemfile changes. `bundler-audit check` and `brakeman` both clean afterward.

## [0.0.13] - 2026-07-20
### Added
- `Procfile` — this repo was missing it entirely, unlike its sibling APIs (pokemon-api, vehicle-api), which both declare `web: bundle exec puma -C config/puma.rb`.

## [0.0.12] - 2026-06-23
### Fixed
- Rate limiting now applies to `GET /lego/sets/lookup` in addition to `GET /lego/sets/random`.

## [0.0.11] - 2026-06-23
### Changed
- Updated `concurrent-ruby` to 1.3.7 to address CVE-2026-54904, CVE-2026-54905, CVE-2026-54906.

## [0.0.10] - 2026-06-22
### Changed
- Updated `brakeman` to 8.0.5.

## [0.0.9] - 2026-06-22
### Changed
- Updated `addressable` to 2.9.0, `nokogiri` to 1.19.4, `puma` to 8.0.2, `rack` to 3.2.6, `rack-session` to 2.1.2, `net-imap` to 0.6.4.1, `erb` to 6.0.4 to address security vulnerabilities.

## [0.0.8] - 2026-06-22
### Added
- `GET /lego/sets/lookup?set_number=60408` — looks up a specific LEGO set by number from Rebrickable, persists to `lego_api_lego_sets`, returns name/external_id/theme/num_parts/image_url. Appends "-1" suffix automatically if not present.
- `ExternalApi::LegoService.lookup_by_number(set_number:)` — direct Rebrickable fetch by set number.

## [0.0.7] - 2026-03-30
### Changed
- Updated mcp to 0.10.0 to address CVE-2026-33946.

## [0.0.6] - 2026-03-28
### Changed
- Fixed theme-filtered random selection to page within the theme result set.
- Return a 404 when a theme filter yields no results instead of empty payloads.

## [0.0.5] - 2026-03-28
### Added
- Added optional theme filtering for `GET /lego/sets/random` using `theme=city|minecraft|creator`.
- Added theme metadata to request logs and API metadata.

## [0.0.4] - 2026-03-28
### Changed
- Namespaced database tables with `lego_api_` prefixes to avoid collisions in shared databases.
- Made the request log FK migration create the namespaced LEGO sets table when missing.
- Fixed the request log foreign key to target `lego_set_id` correctly.
- Corrected schema foreign key to reference `lego_set_id`.

## [0.0.3] - 2026-03-28
### Changed
- Bumped Rails to 8.1.3.
- Updated `actions/cache` to v5 in CI.

## [0.0.2] - 2026-03-28
### Added
- Importmap audit shim for CI and expanded GitHub Actions checks.
- Database schema snapshot for test prep.
- Added system test scaffolding and a health check system test.

### Changed
- Added timeout, empty-result fallback, and safer page selection for Rebrickable lookups.
- Normalized set identifiers to `external_id` to match the database schema.
- Aligned lint formatting with RuboCop array spacing expectations.
- Aligned percent literal delimiters and empty array formatting for RuboCop.

## [0.0.1] - 2026-03-28
### Added
- Initial API for `GET /lego/sets/random` with `persist=false` support.
- Rebrickable API integration via `ExternalApi::LegoService`.
- Lego set persistence with `lego_sets` table and request logging with `request_logs`.
- Rate limiting for `GET /lego/sets/random` via `RATE_LIMIT_PER_MINUTE`.
- Legal endpoints (`/terms`, `/privacy`, `/accessibility`) backed by `config/legal_content.json`.
- Health check endpoint at `GET /up`.

MAJOR: Incremented for incompatible API changes.
MINOR: Incremented for adding functionality in a backwards-compatible manner.
PATCH: Incremented for backwards-compatible bug fixes.

major.minor.patch
