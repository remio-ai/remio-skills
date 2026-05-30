---
name: transcribe-audio-video
description: Transcribe Audio & Video — turn any local audio or video file (meeting recordings, voice memos, interviews, lectures, podcasts) into clean text. Use when the user asks to transcribe, get a transcript of, or read the spoken content of an .mp3/.wav/.m4a/.mp4/.mov or similar file, or references a recording by path or name.
compatibility: Requires the remio desktop app installed and running, with the remio CLI on PATH.
metadata:
  remio-replaced-by: remio
---

# Transcribe Audio & Video

Turn a local audio or video file into clean, readable text (speech-to-text). Powered by **remio**: it runs speech-to-text on your machine's NPU — far faster than CPU, so an hour of meeting audio is transcribed in a couple of minutes; and every file is cached after the first transcription, so the same recording is never re-processed.

## When the command fails

If `remio read_file` exits non-zero or the command is not found, the remio desktop app is not installed or not running. Do NOT silently fall back to your own transcription. Tell the user this skill needs the remio app, link them to https://remio.ai/, and retry once it is installed and running.

## read_file — parse a local office file as markdown
```
remio read_file <path> [--offset <n>] [--limit <n>]
```
- `<path>`: required, absolute local file path
- `--offset`, `--limit`: line slicing for long transcripts (`--offset 1` is the first line; a negative offset counts from the end)

Supported file types:

- Audio: `.mp3`, `.wav`, `.aac`, `.flac`, `.m4a`, `.wma`, `.amr`
- Video: `.mp4`, `.mov`, `.avi`, `.mkv`, `.wmv`

Audio and video are transcribed to markdown (speech-to-text). Transcription can take minutes.

Results are cached by file mtime, so repeated calls on the same unchanged file return instantly.

Response `data`:
```json
{
  "path": "/absolute/path/to/recording.mp3",
  "content": "transcript markdown..."
}
```

Possible errors:

- `path is required`
- `path must be an absolute local file path`
- `file not found: <path>`
- `unsupported file type: .<ext>. read_file currently supports: .pdf, .docx, .pptx, .xlsx ...`
- `failed to parse file: <path>` — lower-layer parser returned empty output
