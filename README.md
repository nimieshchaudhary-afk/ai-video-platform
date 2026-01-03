"""
Phase-1 AutoShots Creator Engine
--------------------------------
- Extracts audio from video
- Detects beats using Essentia
- Cuts video automatically into shots
- Exports each shot as a separate clip

Beginner-friendly, single-file version
"""

import os
import numpy as np
from moviepy.editor import VideoFileClip
import essentia.standard as es


# -----------------------------
# USER SETTINGS (CHANGE THESE)
# -----------------------------
VIDEO_PATH = "input_video.mp4"   # your input video
OUTPUT_DIR = "output_shots"      # where clips will be saved
MIN_SHOT_LENGTH = 0.7            # seconds (avoid too-short clips)


# -----------------------------
# STEP 1: AUDIO EXTRACTION
# -----------------------------
def extract_audio(video_path):
    print("[INFO] Extracting audio from video...")
    video = VideoFileClip(video_path)
    audio_path = "temp_audio.wav"
    video.audio.write_audiofile(audio_path, fps=44100, verbose=False, logger=None)
    video.close()
    return audio_path


# -----------------------------
# STEP 2: BEAT DETECTION
# -----------------------------
def detect_beats(audio_path):
    print("[INFO] Detecting beats using Essentia...")

    loader = es.MonoLoader(filename=audio_path, sampleRate=44100)
    audio = loader()

    rhythm_extractor = es.RhythmExtractor2013(method="multifeature")
    bpm, beats, _, _, _ = rhythm_extractor(audio)

    print(f"[INFO] Estimated BPM: {int(bpm)}")
    return beats.tolist()


# -----------------------------
# STEP 3: CLEAN BEAT POINTS
# -----------------------------
def clean_beats(beats, video_duration):
    print("[INFO] Cleaning beat points...")
    clean = [0.0]

    for b in beats:
        if b - clean[-1] >= MIN_SHOT_LENGTH:
            clean.append(b)

    if video_duration - clean[-1] >= MIN_SHOT_LENGTH:
        clean.append(video_duration)

    return clean


# -----------------------------
# STEP 4: CUT VIDEO INTO SHOTS
# -----------------------------
def create_shots(video_path, cut_points):
    print("[INFO] Creating shots...")

    if not os.path.exists(OUTPUT_DIR):
        os.makedirs(OUTPUT_DIR)

    video = VideoFileClip(video_path)

    for i in range(len(cut_points) - 1):
        start = cut_points[i]
        end = cut_points[i + 1]

        clip = video.subclip(start, end)
        output_path = os.path.join(OUTPUT_DIR, f"shot_{i+1:03d}.mp4")

        print(f"[EXPORT] Shot {i+1}: {start:.2f}s → {end:.2f}s")
        clip.write_videofile(
            output_path,
            codec="libx264",
            audio_codec="aac",
            verbose=False,
            logger=None
        )

        clip.close()

    video.close()


# -----------------------------
# MAIN ENGINE
# -----------------------------
def main():
    if not os.path.exists(VIDEO_PATH):
        raise FileNotFoundError("Input video not found.")

    audio_path = extract_audio(VIDEO_PATH)
    beats = detect_beats(audio_path)

    video = VideoFileClip(VIDEO_PATH)
    duration = video.duration
    video.close()

    cut_points = clean_beats(beats, duration)
    create_shots(VIDEO_PATH, cut_points)

    if os.path.exists(audio_path):
        os.remove(audio_path)

    print("[DONE] AutoShots Phase-1 completed successfully.")


if __name__ == "__main__":
    main()
