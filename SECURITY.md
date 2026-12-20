# Security

Camera Motion Language is a local command-line tool. It reads video files you choose and prints a measurement. This page explains what it touches, what to watch for, and how to report a problem.

## At a glance

| Question | Answer |
|---|---|
| Does it send anything over the network? | No. The scripts contain no networking code. `pip install` downloads the dependencies once, from PyPI. |
| What does it read? | The video files you pass on the command line. |
| What does it write? | Results to standard output (text or JSON). The legacy brightness script writes temporary PNG frames to a system temporary folder and removes them. |
| Does it run other programs? | The legacy script calls `ffprobe` and `ffmpeg`; the evaluation scripts call this project's own Python scripts. All calls pass arguments as a list (no shell), so file names cannot inject commands. |
| Does it change your videos? | No. Files are opened for reading only. |

## Things to be aware of

- **Video files are parsed by native code.** Decoding is done by OpenCV (and FFmpeg for the legacy script). A deliberately malformed video could exploit a bug in those decoders. Keep `opencv-python-headless` (and FFmpeg, if you use the legacy script) up to date, and be careful with videos from sources you do not trust.
- **Dependencies.** Only `numpy` and `opencv-python-headless` (see `requirements.txt`). Install them in a virtual environment as the README shows.
- **Automation.** When you call the tool from scripts or agents, check both `status` and `gate` in the output (see `docs/MACHINE_CONTRACT.md`). Exit code 0 alone does not mean approval.
- **Results are a measurement, not a guarantee.** The metric is a global feature-motion proxy. It does not check faces, identities or content, and should not be the only check before publishing.

## Supported versions

Fixes are made on the `main` branch. Please use the latest version.

## Reporting a vulnerability

Please report security problems privately through GitHub: open this repository's **Security** tab and choose **Report a vulnerability**. Include the steps to reproduce and the tool output. If a video file is needed to reproduce the problem, use a synthetic or public clip; do not attach private footage or personal data.
