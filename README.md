# Digital citizenship starts with checking

Lesson plans and tools for checking where pictures come from.

- [ ] Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- [ ] Create a page and pick the `face-check` template.
- [ ] Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT.
