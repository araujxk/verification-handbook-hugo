# Journalist Verification Kit: Hugo shortcodes

**Version 0.1.0** | Small and still changing.

Steps and tools for checking a photo's origin before it goes in a story.

### In this version

- Hugo shortcodes with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

### Run

- [ ] Install Hugo (extended not required).
- [ ] Set `faceseekRef` in `hugo.toml`.
- [ ] `hugo server`

```bash
hugo server
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
