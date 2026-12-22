# Audio prompts

**Speech**

- Send only the words to be spoken. Put voice, speed, and emotion in the model's
  own fields, or in tags if its schema documents them.
- Write numbers, dates, and abbreviations as they should sound. Spell out unusual
  names by sound.
- Estimate the length at about 150 English words a minute, and cut the script
  before you generate if it must fit a video.
- For a long script, approve a short sample of the voice first. Then keep the
  same voice and settings for every part.
- Clone a voice only with that person's permission.

**Music**

- Give the genre, mood, tempo, main instruments, and length, and say
  "instrumental" if there must be no vocals.
- If a track needs vocals, separate the lyrics from the style prompt when the
  schema supports it. For a voiceover bed, leave space for the narrator.
- Describe the sound instead of naming an artist or song to copy.

**Sound effects**

- Describe one event: the source, the material, the space, and the length, for
  example "heavy wooden door closing in a stone hall, 2 seconds".
- Distinguish one-shot effects from loops. For a loop, use the model's loop
  option when available and listen across the join after export.

Check duration, clipping and leading silence. For speech, listen or transcribe
locally to catch missing words and mispronunciations. Say what you could not
verify; a transcript alone does not establish audio quality.
