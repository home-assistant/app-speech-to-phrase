# Home Assistant App: Speech-to-Phrase

Source repository of the [Speech-to-Phrase][docs] app for Home Assistant.
Users install the app from the [official app repository][index].

The source code of the app is in [`speech_to_phrase`][source].

## Releases

- Every push to `main` builds and publishes the image tagged `dev` and with the short commit SHA.
  These builds can be installed from the [development app repository][dev].
- Publishing a GitHub release builds the image tagged with the release version and `stable`.
  The release notes become the app changelog in the [official app repository][index].

Images are signed with Cosign and published to `ghcr.io/home-assistant/app-speech-to-phrase`.

## Local build

```sh
docker build -t local/app-speech-to-phrase speech_to_phrase
```

[index]: https://github.com/home-assistant/apps
[dev]: https://github.com/home-assistant/apps-dev
[docs]: speech_to_phrase/DOCS.md
[source]: https://github.com/home-assistant/app-speech-to-phrase/tree/main/speech_to_phrase
