# Transcriptor

Upload a short MP3 or WAV recording, then play it back alongside the transcript. I built this Flask app so I could listen to a clip and check the words the recognizer picked up on the same page.

## From upload to transcript

| Input | What happens before recognition |
| --- | --- |
| `.mp3` | pydub uses FFmpeg to convert the recording to WAV. |
| `.wav` | Flask saves the recording and the app renames it directly. |

Both paths produce `static/uploads/audiodata.wav`. [SpeechRec.py](./SpeechRec.py) listens for one phrase and sends the audio to Google Speech Recognition. [The upload page](./templates/upload.html) displays the returned text next to an audio player.

A pause can end the phrase early. Try a short sentence first. The app limits each request to **16 MiB**, and the current upload handler supports audio only.

## Run locally

Use a Python 3.11 virtual environment. For MP3 files, install [FFmpeg](https://ffmpeg.org/download.html) and make sure `ffmpeg` is on your path.

```bash
python -m pip install Flask SpeechRecognition pydub
python -c "import os; os.makedirs('static/uploads', exist_ok=True)"
python -m flask --app main:app run
```

Open [localhost:5000](http://localhost:5000) and choose a file with a lowercase `.mp3` or `.wav` extension.

> **Privacy and storage**  
> Use a non-sensitive sample. Recognition requires internet access, and uploaded audio stays on disk. The app reuses a single filename, so run it locally with one user at a time.

[Original development notes](./TranscriptorReadme/Transcriptor-readme.md)
