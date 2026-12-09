<!-- Written by the SDK's release script. Do not edit here: this file is replaced at each release. -->
# Pocket Sound Bath SDK for Android

Seven singing bowls your users can play with their fingers, and guided listening sessions played on those bowls, as finished screens for your app. The sound is 24-bit lossless, recorded from real bowls.

Version 0.1.0-rc.1. Android 8.1 (API 27) or later. Its only dependency is the Kotlin standard library.

- **Documentation:** https://myersoftsolutions.github.io/pocketsoundbath-docs/0.1.0-rc.1/
- **Quickstart:** https://myersoftsolutions.github.io/pocketsoundbath-docs/0.1.0-rc.1/quickstart.html
- **API reference:** https://myersoftsolutions.github.io/pocketsoundbath-docs/0.1.0-rc.1/reference/index.html
- **For coding agents:** https://myersoftsolutions.github.io/pocketsoundbath-docs/0.1.0-rc.1/llms.txt and the [agent prompts](https://myersoftsolutions.github.io/pocketsoundbath-docs/0.1.0-rc.1/prompts/index.html)

## Install

Add the SDK's Maven address to the repositories in `settings.gradle.kts`:

```kotlin
maven {
    url = uri("https://myersoftsolutions.github.io/pocketsoundbath-android/maven")
    content { includeGroup("com.pocketsoundbath") }
}
```

Add the dependency to your app module's `build.gradle.kts`:

```kotlin
implementation("com.pocketsoundbath:sdk:0.1.0-rc.1")
```

There is nothing to add to your manifest and no R8 or ProGuard rule to write. A version with a hyphen, such as a release candidate, is a pre-release, for evaluation and testing only.

## Use

Configure the SDK once, when your app starts:

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        // Once, at launch. The key is bound to your application id.
        PocketSoundBath.configure(this, "psb_test_…", userId = signedInUserId())
    }
}
```

Then open the bowls over your screen with one call:

```kotlin
class HomeActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.docs_home)
        findViewById<Button>(R.id.open_bowls).setOnClickListener {
            PocketSoundBath.present(this, Experience.PlayBowls)
        }
        findViewById<Button>(R.id.open_sessions).setOnClickListener {
            PocketSoundBath.present(this, Experience.SessionLibrary)
        }
    }
}
```

Or make them the content of an activity of your own:

```kotlin
class BowlsActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(PlayBowlsView(this))
    }
}
```

In a Compose app, host the SDK's views with `AndroidView`:

```kotlin
@Composable
fun BowlsScreen(modifier: Modifier = Modifier) {
    AndroidView(
        modifier = modifier.fillMaxSize(),
        factory = { context -> PlayBowlsView(context) },
    )
}
```

The [Quickstart](https://myersoftsolutions.github.io/pocketsoundbath-docs/0.1.0-rc.1/quickstart.html) goes on from here: listening sessions, events, theming, and what to do when something goes wrong.

## License key

The SDK needs a license key issued for your app's application id. A test key is free for development: write to partnerships@pocketsoundbath.com with your application id. Without a key the SDK still builds and runs, and shows a calm fallback screen in place of the bowls.

## What is in this repository

The compiled SDK, as a Maven repository in the `maven` folder, and the license. Use of the SDK is governed by [LICENSE](LICENSE).
