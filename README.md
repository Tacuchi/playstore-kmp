# playstore-kmp

Agent skill to guide the preparation of a **Kotlin Multiplatform (KMP)** project for Google Play Store release.

## What it covers

- KMP project structure assessment (composeApp vs androidApp modules)
- Upload keystore generation (PKCS12)
- Gradle signing configuration (Kotlin DSL)
- ProGuard/R8 rules with `consumerProguardFiles` for shared modules
- Variant alignment and `matchingFallbacks`
- AAB build and verification

## Install

```bash
npx skills add Tacuchi/playstore-kmp
```

## Compatibility

Works with any agent that supports the [Agent Skills](https://skills.sh/) standard, including:

- [Warp](https://www.warp.dev/)
- [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code)
- [Cursor](https://www.cursor.com/)
- [Windsurf](https://windsurf.com/)
- [GitHub Copilot](https://github.com/features/copilot)

## License

[MIT](LICENSE)
