Compatible File Types

The system supports the following video formats for playback:

    MP4 (H.264 & H.265) (Recommended)
    AVI
    WebM
    MKV
    MOV
    WMV

    Note: H.265 files require more CPU resources, which may impact performance on lower-powered devices like the Raspberry Pi.

Best File Type for Compatibility

For optimal playback, MP4 files encoded with H.264 are recommended. This format provides a good balance between quality and performance, ensuring smooth playback while maintaining reasonable file sizes.
Using the File Converter

To ensure compatibility, you can convert unsupported video files to MP4 (H.264) using the provided Python script.
Conversion Script: FileTypeConversion.py

This script uses FFmpeg to convert various video formats into MP4 (H.264), optimizing them for playback.
How to Use the Script

Ensure FFmpeg is installed
If you don’t have FFmpeg installed, you can install it using:

```sudo apt install ffmpeg```

Run the script with a file path
You must provide the full path to the input and output files when running the script. Example:

python FileTypeConversion.py /home/pi/videos/input.avi /home/pi/videos/output.mp4

This converts input.avi into an MP4 file optimized for playback.

Batch Convert a Folder To convert all supported files in a directory, run:

    python FileTypeConversion.py

    The script will prompt you to enter the full folder path containing the videos.

Conversion Details:

    Uses H.264 for video encoding (libx264).
    Audio is encoded in AAC (128 kbps).
    Optimized for fast start streaming/playback.

By converting all videos to MP4 (H.264), you ensure maximum compatibility and smooth playback on the Raspberry Pi system.