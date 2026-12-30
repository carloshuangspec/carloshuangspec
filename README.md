# Carlos

I build tools for people who generate images in batches and still want to make the final creative decisions themselves. I'm looking for an **AI product engineering internship**.

## ATELIER · A local workspace for AI portraits

When I pick one frame out of a batch, I want to know how I got it. ATELIER keeps the image, its generation settings and my feedback together so I can ask for a specific change without starting over.

- **Generate** — I use a local gateway to queue GPT image jobs and ComfyUI to experiment with pose, facial details and texture.
- **Review** — Each image has a card with its prompt, dimensions and generation details. I can flag a problem on that card and send the image back for another pass.
- **Check the result** — I look for detail lost during export before deciding whether another render is worth doing.

### The 3,074 images I didn't need to enlarge

An early quality check flagged every export under 1,400 pixels on its shorter side. In one audit, 3,074 images in the review pool were already at their best available source resolution. A bigger file would still contain the same source detail.

I changed the question to *what can I actually recover from the source?* Here's a runnable example of that decision.

<details>
<summary>Try the decision rule in Python</summary>

```python
def review(export_px, source_px):
    """Short-edge lengths in pixels. Only compare matching frames."""
    if export_px >= 1400:
        return "keep"
    if source_px is None:
        return "locate source"
    if source_px > export_px + 80:
        return "inspect higher-resolution source"
    if export_px < 1000:
        return "regenerate"
    return "keep at native size"


assert review(1086, 1086) == "keep at native size"
assert review(900, 1600) == "inspect higher-resolution source"
assert review(900, 900) == "regenerate"
assert review(900, None) == "locate source"
```

These thresholds belong to this workflow. They measure available resolution, not whether an image looks good.

</details>

## Other work

- **Muse video** — I'm experimenting with a local reverse proxy for submitting video jobs and retrieving the results.
- **CameraRoll-LR** — A Swift and Python workflow that compares burst photos with Apple Vision, explains each rating and writes editable Lightroom settings to XMP files.
- **VPS operations** — I sell VPS services and test how new requests behave when a primary route times out. In one isolated drill, the first timeout moved new downloads to the backup. Three consecutive failures changed the preferred route. All ten downloads completed.
- **Scheduled delivery** — I maintain a Python workflow that generates one message for two recipients. [Scheduling change](https://github.com/carloshuangspec/wechat-ldr-daily-push/pull/5) · [Regression test fix](https://github.com/carloshuangspec/wechat-ldr-daily-push/commit/308a4267f4adca4da03c487c2e5a3ce5b81c0566)

I'm looking for a team where I can sit with creators, watch where they get stuck and ship a fix they can try the same day.
