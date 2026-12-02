# Check Your Gradle, AGP and Kotlin Versions

Did you know?

flutter analyze has a little-known --suggestions flag.

It runs a quick health check on your project, including whether your Java, Gradle, AGP and Kotlin versions work together.

No build or device needed, so try it first when an Android build fails.

![](260.png)

<!--
Check Gradle, AGP & Kotlin versions

$ flutter analyze --suggestions

AGP 8.13.0 + Kotlin 2.2.21 (supports AGP up to 8.11):

[✗] Java/Gradle/KGP/Android Gradle Plugin:
Incompatible AGP/KGP versions.
AGP Version: 8.13.0, KGP Version: 2.2.21

AGP 9.3.3 + Kotlin 2.3.21:

[✓] Java/Gradle/KGP/Android Gradle Plugin: compatible java/gradle/agp/kgp
-->

---

| Previous | Next |
| -------- | ---- |
| [Count Claude Tokens with ant CLI](../0259-count-claude-tokens-ant-cli/index.md) | [Claude Code Auto-Compact: Safety Net, Not a Plan](../0261-claude-code-autocompact/index.md) |

<!-- TWITTER|https://x.com/biz84/status/2122596348767944886 -->
<!-- LINKEDIN|https://www.linkedin.com/feed/update/urn:li:activity:7528362109076762624/ -->
