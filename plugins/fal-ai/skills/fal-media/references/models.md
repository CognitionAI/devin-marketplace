# Starting models by task

Shortlist only models that accept the available inputs and can deliver the
requested format, size and duration. Confirm IDs and options with
`get_model_schema`. These are examples, not a ranking or fixed prices. If a
model is unavailable, use `search_models` or `recommend_model` for alternatives.

| Task | Candidates |
| - | - |
| Image | `fal-ai/flux-2/klein/9b`, `openai/gpt-image-2`, `fal-ai/nano-banana-pro` |
| Poster or image with type | `fal-ai/nano-banana-2`, `openai/gpt-image-2` |
| Edit or combine images | `fal-ai/nano-banana-2/edit`, `fal-ai/nano-banana-pro/edit`, `openai/gpt-image-2/edit` |
| Cut out a subject | `fal-ai/bria/background/remove` |
| Text to video | `xai/grok-imagine-video/text-to-video`, `bytedance/seedance-2.0/text-to-video` |
| Animate a still | `xai/grok-imagine-video/image-to-video`, `bytedance/seedance-2.0/image-to-video` |
| Video with multiple references | `bytedance/seedance-2.0/reference-to-video` |
| Multiple shots | `fal-ai/kling-video/v3/pro/text-to-video` |
| Edit a clip | `xai/grok-imagine-video/edit-video` |
| Talking portrait from image and audio | `veed/fabric-1.0` |
| Speech | `fal-ai/elevenlabs/tts/multilingual-v2` |
| Sound effects or loops | `fal-ai/elevenlabs/sound-effects/v2`, `fal-ai/stable-audio-25/text-to-audio` |
| Music | `fal-ai/minimax-music/v2.5` |
| Text to 3D | `fal-ai/hunyuan-3d/v3.1/pro/text-to-3d` |
| Image to 3D | `fal-ai/hunyuan-3d/v3.1/pro/image-to-3d`, `fal-ai/trellis-2` |

## Compare like for like

Price the same output on each model. A cheaper rate per second may cost more
if the shortest clip is longer than requested. Check resolution tiers, audio,
minimum charges and the number of outputs per run. If a rate is per megapixel,
use the model's documented rounding, not just the number of images.

Example with illustrative rates: a $1 budget, a $0.60 final and $0.15 drafts
allow two drafts ($0.30) plus the final, leaving $0.10. A third draft would
cost $1.05 in total. Offer the two-draft plan before running anything.
For quote-only requests, show the options, assumptions and recommendation
without asking to upload a reference or starting a job.
