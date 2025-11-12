# Tacotron2 TTS DataSet Preparation

This project provides a Python script and a Jupyter Notebook to automate the process of creating a Text-to-Speech (TTS) dataset from a YouTube video. It downloads the audio, transcribes it using OpenAI's Whisper, splits the audio into clips based on the transcription, and uploads the dataset to the Hugging Face Hub.

## Prerequisites

Before you begin, ensure you have Python installed. You will also need to install the following libraries:

- **yt-dlp**: For downloading YouTube audio.
- **ffmpeg**: For audio manipulation.
- **whisper**: For audio transcription.
- **datasets**: For handling the dataset.
- **soundfile**: For audio file operations.
- **huggingface_hub**: For interacting with the Hugging Face Hub.
- **torch**: For running the Whisper model.
- **pytube**: For downloading YouTube videos.

You can install the Python libraries using pip:

```bash
pip install --upgrade pytube ffmpeg-python git+https://github.com/openai/whisper.git datasets soundfile huggingface_hub torch
```

## Usage

1. **Set up your environment**: Make sure you have all the prerequisites installed.

2. **Provide a YouTube URL**: In the `tacotron2_ddc_dataset_prepare.py` script or the `Tacotron2_DDC_DataSet_PrePare.ipynb` notebook, set the `youtube_url` variable to the URL of the video you want to process.

   ```python
   youtube_url = "https://your-youtube-video-url"
   ```

3. **Run the script**: Execute the script or the notebook. It will:
   - Download the audio from the YouTube video.
   - Transcribe the audio using the Whisper model.
   - Create audio clips and a corresponding transcript.
   - Save the clips in the `MyTTSDataset/wavs` directory and the metadata in `MyTTSDataset/metadata.txt`.

4. **Log in to Hugging Face**: You will be prompted to log in to your Hugging Face account using your token.

5. **Upload the dataset**: The script will then create a new dataset repository on the Hugging Face Hub and upload your dataset. You will need to replace `"your-username/your-dataset-name"` with your desired repository name.

   ```python
   create_repo("your-username/your-dataset-name", repo_type="dataset")
   !huggingface-cli upload "your-dataset-name" "/content/MyTTSDataset" --repo-type dataset
   ```

## Example

Here's an example of how to use the script:

```python
# Set the YouTube URL
youtube_url = "https://youtu.be/BV0YUeam4y8?si=PBQWQ-HjnlRTtZuh"

# Set the output audio file name
audio_out = "my_audio_track"

# Download the audio
download_audio(youtube_url, audio_out)

# ... (rest of the script)
```
