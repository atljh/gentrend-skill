---
name: gentrend
description: Generate and enhance videos and photos with GenTrend from Claude Code. Use when the user asks to animate a photo, make a video from a photo, a clip or text, repeat a movement from a video, edit or create a picture, or improve and upscale a video with GenTrend.
---

# GenTrend

Turn the user's request into a finished file saved next to their source. 1 credit = $0.10.

## Before the first run

The API key is in the `GENTREND_API_KEY` environment variable. If it is empty, ask the user to create a key at https://gentrend.ai/ru/profile?tab=api and run `export GENTREND_API_KEY="…"`. Never print the key or write it into a file.

Read https://gentrend.ai/api.md once: it has every request, field, limit and error. If the `gentrend` MCP tools are connected, use them instead of curl; the fields are the same.

## Every run

1. Get the current models with `GET /models` (tool `list_models`). Do not rely on remembered ids or prices.
2. Pick the mode:
   - a photo comes alive: `image-to-video`;
   - repeat the movement from a clip: `reference-to-video`;
   - video from words: `text-to-video`;
   - change a photo: `image-to-image`; a picture from words: `text-to-image`;
   - sharper video: Video Enhancer, `enhance-standard` (cheap) or `enhance-professional` (best).
3. Prepare the files: apply the EXIF rotation, crop the photo to the video's aspect, convert HEIC to JPEG, keep the longest side within 3072 px.
4. Tell the user the model, the length and the price in credits, and wait for a yes unless they already set a budget.
5. Upload the files, create the job, then check it every 10 seconds. Stay with it until `ready` or `failed`: the task is not finished while the file is not saved. Seedance and the professional enhancer take many minutes; that is normal.
6. Download `outputs[0].url` next to the source and tell the user the path and the cost.

## Rules

- No answer from `POST /jobs`? Look in `GET /jobs` first. A blind repeat pays twice.
- On `failed`, the credits are back. Say what `error` means in plain words and suggest the fix from api.md.
- Only adults who agreed to it.
