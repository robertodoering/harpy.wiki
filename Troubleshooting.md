### Unable to log in ("login failed") without showing the login webview

1. Make sure you have set up your twitter key and secret correctly
   - Follow https://github.com/robertodoering/harpy/wiki/Twitter-key-setup
   - Define the flavor & environment parameters when running the app
     ```sh
     flutter run \
       --flavor free \
       --dart-define=flavor=free \
       --dart-define=twitter_consumer_key=your_consumer_key \
       --dart-define=twitter_consumer_secret=your_consumer_secret
     ```

2. Make sure that your device (emulator / phone) uses the correct date + time (for its timezone)
   - otherwise the twitter api will return with an error

---

### Android emulator crashes when scrolling through the timeline

- An issue with the [video_player](https://pub.dev/packages/video_player) plugin causes the emulator to crash on some setups when multiple videos are playing at the same time.
  - To circumvent this issue disable `autoplay gifs` in the media settings and don't play multiple videos & gifs at the same time
  - Info: https://github.com/flutter/flutter/issues/79623