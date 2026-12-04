### Background Story

The client has recorded important business meetings and needs them transcribed. The requirements are:
Accurate transcription - Must capture all spoken content
Timestamps - Need to know when each part was said
Long recordings - Some meetings are 2+ hours long
Context awareness - Technical terms and names should be correct
Searchable format - Easy to search through transcripts

### Solution to implement

Load audio files & Transcribe them using Whisper
Use prompts to guide transcription & to improve accuracy for technical content
Implement audio chunking for long recordings
Extract timestamps from transcriptions
Add Add timestamps to the chunk results.

### Steps & learnings

Set up the environment: install packages, Set up OpenAI Whisper API access, # Set up OpenAI client and directories for storing recordings were created (recordings & results).

Downloading Sample Meeting Audio: verified and saved inside the recordings folder.

Set the audio file path & Extract a 30-second clip to test basic transcription works:
Opening the file with 'rb' (read binary) is the format the API expects.
response_format="verbose_json": it returns more than plain text. You also get the detected language, the duration, and segments with timestamps, which will be used in the timestamps step later.
The 30 second clip test returns a transcription text that matches what you hear in the clip from Step 2. The language is detected correctly. The duration is correct.

Transcription with Prompts to improve accuracy: worked correctly, and I also save it inside the results folder, file named transcription_with_prompt.md as proof and for better comparisson in next step.
