# 156 — Phase 10.2: Candidate Manifest & Immutable Identity

## Candidate Identification Record

```yaml
release_id: "FOMO-v1.0.0-RC1"
application_id: "com.example.fomo"
version_name: "1.0.0"
version_code: 1
source_repository: "h:\Projects\Fomo APP"
source_commit: "e5478c5e639c5fd5f59fe54377b824de9564727c"
source_branch: "master"
build_toolchain:
  agp_version: "8.1.4"
  gradle_version: "8.2"
  jdk_version: "OpenJDK 17.0.12"
  compile_sdk: 34
  min_sdk: 24
  target_sdk: 34
artifact_identifier: "app/build/outputs/apk/release/app-release-unsigned.apk"
artifact_size_bytes: 2778890
artifact_size_formatted: "2.65 MB"
artifact_digest_sha256: "A36A4959F4281303CFE1C9CD42D922D53A1AD4424051DA961281243F067335E9"
database_schema_version: 2
cryptographic_controls:
  keystore_provider: "AndroidKeyStore"
  algorithm: "AES-256-GCM"
  tag_length_bits: 128
  transport_security: "HTTPS / TLS 1.3 / Certificate Pinning"
optimization_profile:
  r8_minification: true
  resource_shrinking: true
  proguard_rules: "app/proguard-rules.pro"
test_suite_status:
  total_tests: 140
  passed: 140
  failed: 0
  errors: 0
  skipped: 0
  pass_rate: "100%"
android_lint_status:
  errors: 0
  fatal_warnings: 0
candidate_status: "FROZEN_FOR_VERIFICATION"
```
