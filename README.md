# soundcloud-go-plus-check

Small helper that tells you whether a SoundCloud track will only give you a **30-second Go+ preview** (or an encrypted stream) before you try to save it.

It is the check used by [CloudRip](https://cloudrip.app), a free web app for saving SoundCloud tracks you're allowed to keep (your own uploads, free-download and Creative Commons releases) as tagged MP3s.

## Why

Tracks licensed under SoundCloud Go+ terms play in full only for subscribers. Everyone else gets a ~30-second clip. If you don't check the metadata first, you end up serving a complete but 30-second MP3 and your users think your app is broken.

## Signals

| Field | Meaning |
|---|---|
| `policy` = `SNIP` | preview only for non-subscribers |
| `policy` = `BLOCK` | not playable in this region |
| `duration` = 30000 while `full_duration` is larger | snipped stream |
| every `media.transcodings[].snipped` is true | no full stream available |
| `format.protocol` contains `encrypted` | DRM-protected (e.g. `cbc-encrypted-hls`) |

## Code

```python
def is_go_plus_locked(item: dict, transcodings: list) -> bool:
    policy = (item.get("policy") or "").upper()
    if policy in ("BLOCK", "SNIP"):
        return True
    if any("encrypted" in (tc.get("format") or {}).get("protocol", "")
           for tc in transcodings):
        return True
    return bool(transcodings) and all(tc.get("snipped") for tc in transcodings)
```

For display, use `full_duration` and fall back to `duration`.

When the check returns `True`, tell the user the track is a Go+ preview and point them to the official SoundCloud app. Don't try to get around encrypted or subscriber-only audio.

More background: [Why some SoundCloud tracks only play 30 seconds](https://cloudrip.app/blog/why-soundcloud-tracks-play-30-second-preview-go-plus/).

## License

MIT
