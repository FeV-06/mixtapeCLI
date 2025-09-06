# YouTube Mixtape Creator
# I REPEAT IT DID KILL MY DOG
This is a single-file C++ program that automates the creation of a mixtape from YouTube audio. It downloads audio, cuts segments, applies fade-in and fade-out effects, and merges the tracks into a single MP3 file.

## Features

* Interactive input for multiple YouTube URLs.
* Specify start and end times for each song.
* Apply fade-in and fade-out effects.
* Handles special characters in URLs safely.
* Automatically merges all processed songs into `final_mixtape.mp3`.
* Works with Linux systems.

## Prerequisites

* **C++17 compatible compiler** (g++ 7+ recommended)
* **yt-dlp** (updated version)
* **FFmpeg**

### Installing dependencies on Debian/Ubuntu:

```bash
sudo apt update
sudo apt install g++ ffmpeg python3-pip -y
pip3 install --upgrade yt-dlp
```
# AHHHHHHHHHHHHHHH
## Usage

1. Compile the program:

```bash
g++ -std=c++17 -o mixtape mixtape.cpp
```

2. Run the program:

```bash
./mixtape
```

3. Enter the number of songs.

4. For each song, input:

   * YouTube URL (single video URL, not playlist)
   * Start time (HH\:MM\:SS or MM\:SS)
   * End time (HH\:MM\:SS or MM\:SS)
   * Fade-in duration in seconds
   * Fade-out duration in seconds

5. The program will process each song and create `final_mixtape.mp3`.

## Notes

* Make sure URLs are **direct video links**. Avoid playlist URLs.
* Fade-out duration is automatically adjusted if the segment is shorter than the fade.
* Temporary files are deleted after processing.

## Troubleshooting

* If you see `sh: 1: Syntax error: "(" unexpected`, ensure your URL is quoted properly. This program already wraps URLs in single quotes.
* Update yt-dlp if downloads fail:

```bash
yt-dlp -U
```

* Make sure FFmpeg is installed and accessible from the command line.

## License

This project is open-source and free to use for personal purposes.
