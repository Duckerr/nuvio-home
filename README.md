# nuvio-home

Folder artwork and import files for a Nuvio Home layout.

- `covers/`: folder covers with titles (960x540)
- `backdrops/`: the same scenes without text (1920x1080)
- `hover/`: looping animations shown when a folder is hovered or focused (640x360)
- `1-aiometadata-lists.json`: AIOMetadata, Catalogs > Import Setup
- `2-nuvio-folders.json`: Nuvio, Settings > Content & Discovery > Collections > Import

The folder file loads images from this repository, so keep it public and keep the name and the `main` branch.

The Streaming row links to logo images hosted on other sites. If one stops loading, swap its `coverImageUrl` back to `covers/<service>.jpg`.

![Preview](preview.jpg)
