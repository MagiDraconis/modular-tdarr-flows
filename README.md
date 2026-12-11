# Modular Tdarr Flows

Based on [jordanlambrecht/modular-tdarr-flows](https://github.com/jordanlambrecht/modular-tdarr-flows).
Many thanks to [Jordan Lambrecht](https://github.com/jordanlambrecht) for creating and sharing the original modular flows.

The idea is that the entire system is 'modular.' A handful of library variables
can be configured to suit the media being transcoded. For example, some files
may only require subtitle cleaning, while others may require a full transcode.

- Tuning for anime content is:

`-tune animation -bf 3 -maxrate 2000k -bufsize 4400k -x265-params "frame-threads=6:deblock=-2:-2:psy-rd=1:psy-rdoq=0.5:aq-mode=1:aq-strength=0.80:ipratio=1.4:pbratio=1.3:qpmax=69:qpmin=10:no-cu-lossless=1:no-amp=1:no-rect=1:rskip=1:ctu-info=0:limit-refs=1:no-aq-motion=1:scenecut=40:scenecut-bias=0.1:no-sao=1:strong-intra-smoothing=0:no-sao=1"`

- Tuning for non-anime content is:

`-x265-params "frame-threads=6:deblock=-2:-2:psy-rd=1.1:psy-rdoq=1:aq-mode=1:aq-strength=0.80:ipratio=1.4:pbratio=1.3:qpmax=69:qpmin=10:no-cu-lossless=1:no-amp=1:no-rect=1:rskip=1:ctu-info=0:limit-refs=1:no-aq-motion=1:no-dynamic-refine=1:scenecut=40:scenecut-bias=0.1"`

- HDR to SDR conversion uses:

`-vf libplacebo=tonemapping=spline:peak_detect=true:gamut_mode=perceptual:colorspace=bt709:color_primaries=bt709:color_trc=bt709:range=tv:format=yuv420p10le:dithering=blue`

## Variables

### Global Variables

`Tools > Global Variables`

Global variables act as a de facto dotenv for sensitive or easily
forgettable information. The groups include Plex library IDs, Plex tokens,
volume mapping paths, Arr URLs, and Arr tokens. Tdarr paths and Plex paths
may differ because of Docker bind mounts.

You can find instructions on how to get your Plex library IDs
[here](https://support.plex.tv/articles/201638786-plex-media-server-url-commands/).

| Variable               | Key Example                          | Category             | Arg                                                      |
| ---------------------- | ------------------------------------ | -------------------- | -------------------------------------------------------- |
| plex_path_movies       | /Volumes/Drive_01/data/media/movies/ | Plex Path            | `{{{args.userVariables.global.plex_path_movies}}}`       |
| plex_path_tv           | /Volumes/Drive_02/data/media/tv/     | Plex Path            | `{{{args.userVariables.global.plex_path_tv}}}`           |
| plex_path_anime        | /Volumes/Drive_03/data/media/anime/  | Plex Path            | `{{{args.userVariables.global.plex_path_anime}}}`        |
| plex_libraryKey_movies | 1                                    | Plex Library Key     | `{{{args.userVariables.global.plex_libraryKey_movies}}}` |
| plex_libraryKey_tv     | 2                                    | Plex Library Key     | `{{{args.userVariables.global.plex_libraryKey_tv}}}`     |
| plex_libraryKey_anime  | 3                                    | Plex Library Key     | `{{{args.userVariables.global.plex_libraryKey_anime}}}`  |
| tdarr_path_movies      | /mnt/01/media/movies/                | TDARR Volume Mapping | `{{{args.userVariables.global.tdarr_path_movies}}}`      |
| tdarr_path_tv          | /mnt/02/media/movies/                | TDARR Volume Mapping | `{{{args.userVariables.global.tdarr_path_tv}}}`          |
| tdarr_path_anime       | /mnt/03/media/movies/                | TDARR Volume Mapping | `{{{args.userVariables.global.tdarr_path_anime}}}`       |
| plex_token             | xxxxxxxxxxxxx                        | Plex Token           | `{{{args.userVariables.global.plex_token}}}`             |
| url_plex               | 192.168.1.xx                         | Plex IP              | `{{{args.userVariables.global.url_radarr}}}`             |
| url_radarr             | http://192.168.1.xx:8989             | Arr URL              | `{{{args.userVariables.global.url_radarr}}}`             |
| url_sonarr             | http://192.168.1.xx:8989             | Arr URL              | `{{{args.userVariables.global.url_sonarr}}}`             |
| url_sonarrAnime        | http://192.168.1.xx:8989             | Arr URL              | `{{{args.userVariables.global.url_sonarrAnime}}}`        |
| api_key_radarr         | xxxxxxxxxxxxx                        | API Key              | `{{{args.userVariables.global.api_key_radarr}}}`         |
| api_key_sonarr         | xxxxxxxxxxxxx                        | API Key              | `{{{args.userVariables.global.api_key_sonarr}}}`         |
| api_key_sonarrAnime    | xxxxxxxxxxxxx                        | API Key              | `{{{args.userVariables.global.api_key_sonarrAnime}}}`    |
| api_key_tmdb           | xxxxxxxxxxxxx                        | API Key              | `{{{args.userVariables.global.api_key_tmdb}}}`           |

### Library Variables

| Variable                 | Key Example | Used By Flow                   | Arg                                                         | Note                                                                              |
| ------------------------ | ----------- | ------------------------------ | ----------------------------------------------------------- | --------------------------------------------------------------------------------- |
| name                     | MOVIES      | All                            | `{{{args.userVariables.library.name}}}`                     | Must be all uppercase                                                             |
| enable_audio_cleaning    | true        | Controller & Audio Cleaning    | `{{{args.userVariables.library.enable_audio_cleaning}}}`    | lowercase, true/false                                                             |
| enable_subs_cleaning     | true        | Controller & Subs Cleaning     | `{{{args.userVariables.library.enable_subs_cleaning}}}`     | lowercase, true/false                                                             |
| enable_health_check      | true        | Controller & Health Check       | `{{{args.userVariables.library.enable_health_check}}}`      | Optional. Enable the quick source health check before processing. |
| enable_audio_transcoding | true        | Controller & Audio Transcoding | `{{{args.userVariables.library.enable_audio_transcoding}}}` | lowercase, true/false                                                             |
| enable_video_transcoding | true        | Controller & Video Transcoding | `{{{args.userVariables.library.enable_video_transcoding}}}` | lowercase, true/false                                                             |
| enable_notifications     | true        | Controller & Notification      | `{{{args.userVariables.library.enable_notifications}}}`     | **Not yet implemented**                                                           |
| enable_control_flow      | true        | All                            | `{{{args.userVariables.library.enable_control_flow}}}`      | Prevents returning to the controller                                              |
| quality_level            | 21          | Video Transcoding              | `{{{args.userVariables.library.quality_level}}}`            | 18 to 25 recommended. lower = higher quality                                      |
| use_nvenc                | false       | Video Transcoding              | `{{{args.userVariables.library.use_nvenc}}}`                | lowercase, true/false                                                             |
| ffmpeg_preset            | slower      | Video Transcoding              | `{{{args.userVariables.library.ffmpeg_preset}}}`            | lowercase. Options: slower, slow, medium, fast, faster. NVENC cannot use 'slower' |
| use_foreign              | false       | Subtitle                       | `{{{args.userVariables.library.use_foreign}}}`              | Optional                                                                          |
| use_checkpoints          | false       | Controller                     | `{{{args.userVariables.library.useCheckpoints}}}`           | Optional. Replace the source file after each flow?                   |
| check_hardlinks          | true        | Controller                     | `{{{args.userVariables.library.check_hardlinks}}}`          | Optional. Filter check to see if video is hard linked anywhere.                   |
| output_directory         | /output/movies | Cleanup                     | `{{{args.userVariables.library.output_directory}}}`         | Destination directory; relative paths are retained. |

## Audio

For playback compatibility, the audio flow aims to provide a base AAC 2ch
track where needed. Additional tracks may be retained, depending on the source
audio. A few example target scenarios:

- Source: 8ch FLAC | Outcome: 8ch AC3, no 6ch, 2ch AAC
- Source: 6ch AAC | Outcome: 6ch AAC, 2ch AAC
- Source: 6ch DTS | Outcome: 6ch EAC3 (640 kbit/s), 2ch AAC
- Source: 2ch AC3 | Outcome: 2ch AAC
- Source: 2ch AAC | Outcome: 2ch AAC

The normal audio flow retains AAC, AC3 and EAC3. DTS is converted to EAC3
at 640 kbit/s, and the active six-channel creation logic targets EAC3 instead
of AC3. The final normal-branch codec removal list is:
dca,dts,flac,mp2,mp3,truehd,vorbis,wav,wma.
Language filtering, stream ordering and language-tag normalization have been
adjusted. The normalization step does not verify the actual spoken language.

If `{{{args.userVariables.library.is_remux}}}` is set to `true`, the separate
AAC-oriented remux branch is used.

The audio cleaning and transcoding flows now use native duration and file-size
ratio checks. The size bounds are 75–125% for cleaning and 65–125% for
transcoding; the transcoding duration bounds are 99–101%.

## Customizing for Your Personal Setup

The flows contain worker assignments for a multi-node setup. For single-node
or differently configured installations, adjust these flows accordingly.
Comments on the flows help pinpoint which ones need to be adjusted.

### Controller Flow

- Bypass `🧠 | 🤖 Tags: Worker Type (MEDIA SERVER)` at the top of the flow.
- Bypass `🧠 | 🤖 Tags: Worker Type (PC)` at the top-middle of the flow after
  the 'copy to working directory' plugin.

### Subtitle Flow

- Subtitle language filtering and ordering have been adjusted.

### Audio Cleaning Flow

- Adjust the `pc-only` worker assignment for your setup.

### Audio Transcoding Flow

- No adjustments needed.

### Video Transcoding Flow

- Bypass `Tags: Worker Type GPU` after the NVENC decision making plugin towards
  the middle.
- Bypass `Tags: Worker Type CPU` after the NVENC decision making plugin towards
  the middle.
- Adjust the `mapped` CPU worker assignment used for validation after transcoding.

### Cleanup Flow

- A thorough health check runs on a `pc-only` CPU or GPU worker before
  switching to a `mapped` CPU worker for final file operations.
- A health check failure stops the cleanup flow before final replacement.
- Configure `output_directory` for each library to move processed files
  while retaining their relative paths.
- Adjust the worker assignments for single-node setups.

The health check uses automatic stream selection and does not explicitly
validate every stream. Review the inherited copy/delete fallback before
unattended use: a failed final move followed by cache cleanup may risk data loss.

### Notification Flow

- No adjustments needed.

## ToDo

- Add support for commentary filtering (low priority)
- Add optional library variables for FileSizeLowerBoundsCheck and
  FileSizeUpperBoundsCheck (high priority)
- Add additional emoji indicators unique to each flow state (high priority)
- Add a way to specify the target audio format (e.g., AC3, EAC3, AAC) (low priority)
  or something like KeepAc3
- Add variable to set the maximum number of audio channels to keep (low
  priority)
- Add optional variable to enable Loudnorm processing (medium priority)
- ~~Add 'checkpoint' file overwrites. If enabled, the controller flow will
  overwrite the original file after each module. For example, if audio
  transcoding is successful but video transcoding fails, the audio transcoding
  will have already overwritten the original file. When the flow is retried, it
  will bypass all the work needed for audio transcoding and go directly to video
  transcoding, saving time/resources.~~ ✅ Done!
- Change variable names to camelCase (low priority)
- Replace images in /docs with updated screenshots (high priority)
- Add additional documentation for checkpoint and hardlink variables/logic
