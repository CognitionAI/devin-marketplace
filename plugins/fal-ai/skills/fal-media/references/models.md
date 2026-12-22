# Starting models by task

These are starting points, not a ranking. Models change often, so confirm each ID
with `get_model_schema` and its price with `get_pricing` before you use it. If one
is missing, use `recommend_model`.

| Task | Draft | Final |
| - | - | - |
| Image | `fal-ai/flux-2/klein/9b` | `openai/gpt-image-2` or `fal-ai/nano-banana-pro` |
| Image with exact text, UI, or a poster | `fal-ai/nano-banana-2` | `openai/gpt-image-2` |
| Edit or combine images | `fal-ai/nano-banana-2/edit` | `fal-ai/nano-banana-pro/edit` or `openai/gpt-image-2/edit` |
| Text to video | `xai/grok-imagine-video/text-to-video` | `bytedance/seedance-2.0/text-to-video` |
| Image to video | `xai/grok-imagine-video/image-to-video` | `bytedance/seedance-2.0/image-to-video` |
| Video that follows reference images | | `bytedance/seedance-2.0/reference-to-video` |
| Several shots in one video | | `fal-ai/kling-video/v3/pro/text-to-video` |
| Edit a video | | `xai/grok-imagine-video/edit-video` |
| Talking portrait from an image and audio | | `veed/fabric-1.0` |

For speech, music, sound effects, 3D, and anything else, call `recommend_model`
with the task, language, and length.
