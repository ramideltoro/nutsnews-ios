# NutsNews iOS

Native SwiftUI iOS app for NutsNews.

Shared product and iOS documentation lives in `ramideltoro/nutsnews-docs` so documentation-only updates do not trigger iOS app workflows.

## Current MVP

- Native SwiftUI article feed
- Thumbnail image loading
- Native Article Detail screen
- In-app Safari reader for original stories
- Share support
- Strong amber/dark NutsNews visual theme
- Custom amber/dark AppIcon asset catalog
- Branded SwiftUI startup splash screen with 1.5-second smooth fade/scale transition
- Bundle identifier: `com.nutsnews.app`

## Open locally

```bash
cd /Users/ramideltoro/WebstormProjects/nutsnews-ios
open NutsNews/NutsNews.xcodeproj
```

Choose an iPhone simulator and press `Command + R`.

## API

The app reads articles from:

```text
https://www.nutsnews.com/api/articles
```

The app supports both camelCase and snake_case article fields, including `thumbnailUrl`, `thumbnail_url`, `imageUrl`, and `image_url`.

No Supabase service keys, OpenAI keys, Cloudflare secrets, or Apple signing secrets belong in this repo.

## Documentation

- Shared documentation: https://github.com/ramideltoro/nutsnews-docs
- iOS update notes: https://github.com/ramideltoro/nutsnews-docs/tree/main/ios
