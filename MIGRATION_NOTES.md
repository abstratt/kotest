# Migration Notes

Residual `scan_usages.py` hits reviewed during task 06. None require a code change:
each is either a false positive (the receiver is not a migrated Gradle type) or a
surviving operator/assignment form that the change-minimization / operator-overload
rule in `MIGRATION_RULES.md` requires us to leave unchanged. Documented here per site.

## Category B — false positives (JUnit Platform `TestEngine`, not Gradle)

### `kotest-runner/kotest-runner-junit-platform/src/jvmMain/kotlin/io/kotest/runner/junit/platform/KotestJunitPlatformTestEngine.kt`
The class is `KotestJunitPlatformTestEngine : org.junit.platform.engine.TestEngine`; both
hits are interface overrides of that JUnit Platform type, not Gradle accessors.
- line 41: `override fun getId(): String` — `org.junit.platform.engine.TestEngine.getId()`, not `org.gradle.plugin.devel.PluginDeclaration.id`.
- line 42: `override fun getGroupId(): Optional<String>` — `org.junit.platform.engine.TestEngine.getGroupId()`, not `org.gradle.api.publish.maven.MavenPublication.groupId`.

## Category C — surviving `+=` in Kotlin DSL / AGP false positive

### `buildSrc/src/main/kotlin/kotlin-conventions.gradle.kts`
- line 19: `jvmArgumentProviders += SystemPropertiesArgumentProvider(...)` on a `Test` task in a `.gradle.kts` file. In Kotlin DSL the `org.gradle.kotlin.dsl` package is implicitly imported, so `+=` keeps compiling against the (lazy) list property; rewriting it to `.add(...)` would be a defect per the absolute operator-overload rule. Left unchanged.

### `kotest-tests/kotest-tests-android-instrumentation/build.gradle.kts`
- line 23: `excludes += "/META-INF/{...}"` is inside the Android `packaging { resources { ... } }` block — receiver is `com.android.build.api.dsl.ResourcesPackaging.excludes` (an AGP `MutableSet<String>`), not Gradle `JacocoTaskExtension.excludes`. False positive; `+=` also survives in `.kts` regardless. Left unchanged.

> Note: the Category D `classpath = …` assignments in `KotestPlugin.kt` (originally logged here) were
> resolved during task 08 — adding `import org.gradle.kotlin.dsl.assign` keeps the `=` form compiling
> against the now-`ConfigurableFileCollection` property (a plain `.kt` file in a `kotlin-dsl` module does
> not auto-import the overload, contrary to `.gradle.kts`). See the task-08 commit.
