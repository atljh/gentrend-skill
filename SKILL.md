---
name: gentrend
description: >-
  Generate and enhance videos and photos with GenTrend (gentrend.ai) from Claude Code, and save the finished
  file next to the user's source. Use when the user wants to animate a photo, make a video from a photo, a clip
  or a text, repeat the movement from a video with another person, make a character speak, create or edit a
  picture, or improve and upscale a video. Also use for questions about GenTrend prices, balance, models or a
  render that failed. Russian requests that match: «оживи фото», «сделай видео из фото», «повтори движение из
  видео», «сгенерируй картинку», «замени фон», «улучши качество видео», «сделай видео чётче».
---

# GenTrend

GenTrend renders videos and pictures with several models behind one API and one credit balance.
Your job is to turn a plain request into a finished file: pick the model, prepare the files, name the price, run it, wait, save.

Answer in the user's language. Say what is happening in plain words, without endpoint names or JSON.

## What it can do

| The user wants | Mode | What to give it |
|---|---|---|
| a photo to come alive | `image-to-video` | one photo, a prompt; some models also take the closing frame in `endImage` |
| a person from a photo to repeat a clip | `reference-to-video` | photos, a clip in `video`, a prompt |
| a character to speak with a given voice | `reference-to-video` of a model with `inputs.audio` | a photo, a WAV of 2 to 15 seconds in `audio`, the line itself in the prompt |
| a video from words | `text-to-video` | a prompt |
| a photo changed: background, clothes, objects, style | `image-to-image` | one or more photos, a prompt |
| a picture from words | `text-to-image` | a prompt |
| a sharper, larger video | `enhance-standard`, `enhance-professional` | a clip in `video`, no prompt |

It does not cut, join or subtitle videos. Do that yourself with `ffmpeg` if it is needed.
Voice cloning and the viral-score analysis exist only on the website.

## Set up once

1. The API key is read from the `GENTREND_API_KEY` environment variable. Check that it is set without printing it:
   `[ -n "$GENTREND_API_KEY" ] && echo "key is set" || echo "no key"`
2. No key? Ask the user to create one at https://gentrend.ai/ru/profile?tab=api and to add this line to `~/.zshrc` (Mac) or `~/.bashrc` (Linux), then to open a new terminal: `export GENTREND_API_KEY="…"`. They should not paste the key into the chat.
3. Never print the key, write it into a file or put it into a URL.

If the `gentrend` MCP tools are connected (`list_models`, `get_balance`, `create_upload`, `create_job`, `get_job`, `list_jobs`), use them instead of curl. The fields and the rules are the same; you still upload the file bytes yourself.

## Choose a model

Ask for the current list every time. Models, limits and prices change, so do not rely on remembered ones:

```bash
curl -s https://gentrend.ai/api/v1/models -H "Authorization: Bearer $GENTREND_API_KEY" |
  jq -r '.models[] | .id as $m | .modes[] | "\($m) \(.id) \(.params) \(.price)"'
```

If the user named a model, use it. Otherwise start from this and check it against the list:

- **Wan 3.0**: the default for a photo or a clip. Inexpensive and quick.
- **HappyWan**: a choice of 480p, 720p and 1080p, a closing frame, a voice, up to 9 photos. 480p is the cheap way to try an idea.
- **Seedance 2.0, 2.5 and 2.5 Lite**: the more expensive family, with a closing frame, a voice and up to 9 photos. Slower. Offer it when the first result is not good enough.
- **Gemini Omni Flash**: ready in about half a minute. 9:16 and 16:9 only.
- **GenTrendMod**: puts the person from the photo into the clip in place of the one who is there. The result is as long as the clip.
- **Nano Banana Pro, Seedream 5 Pro, GPT Image 2**: pictures. Take the cheapest that offers the size.
- **Video Enhancer**: `enhance-standard` is cheap and enough for most clips; `enhance-professional` is slower, costs several times more and restores more detail. `style` is `hd` (sharper) or `natural` (softer).

Models marked 18+ or without a content filter: only if the user asks for them by name.

## Count the price

1 credit = $0.10. From the mode's `price`, for the chosen resolution (`default` if there is no choice):

- video: `credits × seconds`, plus `plusPerRun` if there is one;
- with a clip in a mode that has `referenceShare`: `credits × referenceShare × (seconds + clip seconds)`, but never less than `credits × seconds`. A clip longer than the video is cut to its length first;
- modes with `durationFromReference`: `credits × clip seconds, rounded up`;
- picture: `credits`, plus `perExtraImage` for every photo after the first.

Round the total up to 0.01. Tell the user the model, the length, the resolution and the price, and wait for a yes. If they set a budget or said to go ahead, start at once and stay inside it. The exact charge comes back as `cost`.

## Prepare the files

Work on copies; never change the user's original.

- **Photo**: apply the EXIF rotation, convert HEIC to JPEG, keep the longest side within 3072 px and the shortest at least 340 px, up to 6 MB. For a video, crop to the shape you will ask for (9:16, 1:1 or 16:9): several models take the shape from the photo. Look at the crop before uploading it: the face and hands must stay in the frame. For `image-to-image` keep the frame whole.
- **Clip**: MP4 or MOV up to 50 MB, H.264 is the safest. Keep a movement clip within 15 seconds with sides from 512 to 2160 px. The mode's `referenceEdges`, `referencePixels` and `reference…Seconds` say more. If only a part is needed, cut it first: its seconds are paid for.
- **Recording**: WAV, 2 to 15 seconds.

Photo for a 9:16 video:

```bash
ffmpeg -v error -y -i photo.jpg -vf "crop='min(iw,ih*9/16)':'min(ih,iw*16/9)',scale='min(1440,iw)':-2" -frames:v 1 -q:v 2 "${TMPDIR:-/tmp}/upload.jpg"
```

## Write the prompt

- Describe one short scene: who, what they do, how the camera moves, the light. A few seconds hold one action, not a story.
- English works best with every model. Put the words a character must say in quotes in their own language and name the language.
- With a photo, do not describe the face again: write what changes. Add "static camera" if nothing should move.
- With a clip, say what comes from where: "The person from the photo repeats the movement from the video". Do not ask to "edit" the clip.
- With a voice, match `seconds` to the length of the line. Leftover seconds get filled with invented speech.
- For `image-to-image`, name what to change and what to keep: "Replace the background with a night city. Keep the face, pose and clothes".
- Show the user the prompt together with the price if they did not write it themselves.

## Run it

Works in bash and zsh; needs `curl` and `jq`. Shell functions do not survive between commands, so keep this and the calls in one script:

```bash
API=https://gentrend.ai/api/v1
AUTH="Authorization: Bearer $GENTREND_API_KEY"

# upload FILE TYPE -> prints the address to use in the job
upload() {
  local grant; grant=$(curl -sf -X POST "$API/uploads" -H "$AUTH" -H 'Content-Type: application/json' -d "{\"contentType\":\"$2\"}") || return 1
  echo "$grant" | jq -r '.headers | to_entries[] | "\(.key): \(.value)"' |
    curl -sf -X PUT "$(echo "$grant" | jq -r .url)" -H @- --data-binary "@$1" > /dev/null || return 1
  echo "$grant" | jq -r .fileUrl
}

PHOTO=$(upload "${TMPDIR:-/tmp}/upload.jpg" image/jpeg) || { echo "upload failed"; exit 1; }

jq -n --arg photo "$PHOTO" '{
  modelId: "wan-3-reapi", modeId: "image-to-video", images: [$photo],
  prompt: "The person turns to the camera and smiles, slow push-in",
  seconds: 5, aspect: "9:16", resolution: "720p"
}' | curl -s -X POST "$API/jobs" -H "$AUTH" -H 'Content-Type: application/json' -d @- |
  jq '{id: .job.id, cost, balance, error, detail, need}'
```

Then wait, with the id from the answer:

```bash
JOB=…
while :; do
  R=$(curl -s "https://gentrend.ai/api/v1/jobs/$JOB" -H "Authorization: Bearer $GENTREND_API_KEY")
  case $(echo "$R" | jq -r .job.status) in
    ready) curl -sf -o result.mp4 "$(echo "$R" | jq -r '.job.outputs[0].url')" && echo saved; break ;;
    failed) echo "$R" | jq '.job | {error, refunded}'; break ;;
  esac
  sleep 10
done
```

Other jobs differ only in the body:

- repeat a movement: `modeId: "reference-to-video"`, `images: [$photo]`, `video: $clip`, `seconds`, `aspect`;
- enhance a video: `modelId: "enhance-video-reapi"`, `modeId: "enhance-standard"`, `video: $clip`, `resolution: "1080p"`, `style: "hd"`, and nothing else;
- edit a photo: `modeId: "image-to-image"`, `images: [$photo]`, `prompt`, `resolution`, without `seconds`.

Several photos reach the model in the order of `images`. Call them `@Image1`, `@Image2` and so on in the prompt, and a clip `@Video1`: "the person from @Image1 wears the dress from @Image2".

Send only the parameters the mode lists. A picture is saved with the extension from its address, not as mp4.

## Wait for it

Usual times: a picture up to a few minutes; Gemini Omni half a minute; Wan 2 to 15 minutes; HappyWan 2 to 10; Seedance 4 to 10; GenTrendMod 5 to 15 and longer in a queue; Video Enhancer 3 to 10, professional 10 to 15 or more.

A single command may be cut off before that. Repeat the waiting loop in portions of a few minutes, or run it in the background only if you will be woken when it ends. Stay with the job until `ready` or `failed`: the task is not finished while the file is not saved. A long `running` is not a failure, so do not start a second job.

## Finish

1. Save the file next to the source under a clear name, such as `photo-wave.mp4`. Do not overwrite anything.
2. Look at the result: take a few frames with `ffmpeg` and check the face, the hands and the action.
3. Tell the user the path, the cost and the balance left, and honestly name what did not work out. Offer one concrete improvement and its price. Do not run it again without a yes.

## If something goes wrong

- **No answer from `POST /jobs`**: the job may exist and be paid for. Look in `GET /jobs` before repeating.
- **`insufficient_credits`**: `need` is the price. The balance is topped up at https://gentrend.ai/ru/pricing.
- **`rate_limited`**: wait for the seconds in the `Retry-After` header. The limit is 10 jobs a minute and 60 uploads an hour, shared with the website.
- **`bad_input`, `bad_request`**: `detail` says which field is wrong. Compare it with the mode in `GET /models`.
- **`unauthorized`**: the key was replaced or revoked; ask for a new one.
- **Status `failed`**: the credits come back by themselves, check `refunded`. Then by `error`:
  - `content_policy_violation`: reword the prompt;
  - `blocked_image`, `blocked_faces`, `blocked_video`: the model refused the file; try another photo or model;
  - `blocked_output`, `blocked_output_sensitive`, `no_media_generated`: run it again or reword, the user decides;
  - `blocked_audio`: send `"audioEnabled": false` or run it again;
  - `face_detection_error`: a clear, front-lit photo is needed;
  - `bad_video`, `bad_video_timing`: re-encode the clip to H.264 MP4 with ffmpeg;
  - `bad_reference_length`: the clip or recording is too short or too long;
  - `timed_out`, `provider_unreachable`, `not_submitted`: not the user's fault; try later or use another model.

Every field, limit and error: https://gentrend.ai/api.md. Read it when this file is not enough.

## Rules

- Only photos, clips and voices of adults who agreed to it. No minors, no deception in someone else's name.
- Every run costs money: one yes covers one run, unless the user set a budget.
- Uploaded files open for anyone with the link and are deleted after 30 days. Say so if the material is private.
