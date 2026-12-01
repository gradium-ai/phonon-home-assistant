# Changelog

## 0.9.0

- Runs the Phonon 0.9.0 server.
- Speech to text with Graphon: set the new **Speech-to-text model** option and
  Home Assistant offers Graphon as a speech-to-text engine. It transcribes
  while you speak.
- New **Text to speech** option, to use the app for speech to text alone.

## 0.7.1

- Runs the Phonon 0.7.1 server.
- New **Volume boost (dB)** option to make the speech louder without clipping.

## 0.4.0

- Runs the Phonon 0.4.0 server.
- No model needed: English uses Phonon 31m, and French, German, Spanish and
  Portuguese use their Phonon 40m model (gated: set a Hugging Face token).
- The voices of the Phonon voice catalog in your language are listed in Home
  Assistant.
- The **Model** option takes `owner/name@commit` for a pinned version. The
  **Revision** option is gone.

## 0.1.0

- First release: Phonon over the Wyoming protocol, with streaming.
