# Carlos

**[打开交互作品集 · View my portfolio ↗](https://carloshuangspec.github.io/)**  
[微信推送](https://carloshuangspec.github.io/#delivery) · [连拍选片](https://carloshuangspec.github.io/#burst) · [原图检查](https://carloshuangspec.github.io/#source) · [VPS 演练](https://carloshuangspec.github.io/#routes)

I build AI tools for everyday work, from a daily message shared across time zones to a photo review queue. I'm looking for an **AI product engineering internship**.

## WeChat Daily · Two triggers, one message

A scheduled job and an external trigger can both start the same day's delivery. I use a Git tag keyed to the Shanghai date to decide which run can proceed. The winner generates one message and submits it separately to two recipients.

What if only the first request succeeds? Retrying the entire batch could send a duplicate. The workflow records the partial result and stops for review. [Try the three delivery scenarios](https://carloshuangspec.github.io/#delivery) in a browser without sending any messages.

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

## CameraRoll-LR · A review queue for Apple Photos

The photo I want to keep from a burst isn't always the sharpest one. I built a review queue that tells me *why* a frame was flagged and leaves the final choice to me.

1. **Group** — Swift and Apple Vision extract scene and face-quality signals. Python compares capture times, color and a 12 × 8 brightness grid to group similar frames.
2. **Review** — Separate albums collect near-duplicates and single shots with potential issues. Each suggestion has a reason, such as clipped highlights or a stronger frame in the same burst.
3. **Edit** — Selected frames get editable Lightroom settings in XMP sidecars. The Apple Photos workflow checks for existing edits and verifies that Live Photos still have a readable motion component after writeback.

I demo this with three synthetic records: one alternate, one keeper and one frame flagged for review. Only the keeper gets a new color treatment.

## Other work

- **Muse video** — I'm experimenting with a local reverse proxy for submitting video jobs and retrieving the results.
- **VPS operations** — I sell VPS services and test how new requests behave when a primary route times out. In one isolated drill, the first timeout moved new downloads to the backup. Three consecutive failures changed the preferred route. All ten downloads completed.

I'm looking for a team where I can sit with creators, watch where they get stuck and ship a fix they can try the same day.
