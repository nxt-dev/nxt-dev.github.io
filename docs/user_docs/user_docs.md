# mkdocs install Notes

mkdocs is very well documented, go figure 
https://www.mkdocs.org/

# Setup
1. Create a conda environment based on nxt_user_docs_env.yml; `nxtuserdocs`
2. Launch anaconda shell, `conda activate nxtuserdocs`
3. Navigate to `nxt-dev.github.io/docs/user_docs/`, run `mkdocs serve`
4. point your brower to: http://127.0.0.1:8000/

# Theme
- Currently using an overloaded `mkdocs` default theme, set in `mkdocs.yml`
- To switch themes, clone the theme of your choice https://github.com/mkdocs/mkdocs/wiki/MkDocs-Themes
- Specify that theme in the `mkdocs.yml`. Be sure to comment out the `custom_dir` as that CSS is relative to the `mkdocs` theme

        theme:
        name: material
        # name: mkdocs
        highlightjs: true
        hljs_style: tomorrow-night
        hljs_languages:
            - yaml
            - json
            - python
        # custom_dir: custom_theme/

        # extra_css: [extra.css]

# Changing CSS
- In chrome, right click and `inspect`.
- Click through the html to hilight the element you want to look at.
- In the styles tab, override the CSS to prototype live in your page, then apply that change in `bootstrap.css` or `base.css`
- If you have another theme, you need to specify another `custom_dir` in your `mkdocs.yml`

# Editing
I've been using https://marktext.app/
I turned on auto save, and chagnes get picked up by server right away
marktext supports drag/drop image placement, but does with absolute paths. 

Place images in `/images` and drag drop, then strip the absolute path.

# GIFs and videos in What's New

New features can show themselves working, with a GIF or a short video
beside their entry in `docs/whats_new.md`. Keep them in
`docs/media/whats_new/`, named after the feature, such as
`live_look.gif`.

- **GIF**, for a few seconds of the editor: written like an image, and it
  plays by itself.

        ![Choosing a look in Preferences](media/whats_new/live_look.gif)

- **MP4**, for anything longer or with a lot of motion, which is far
  smaller than the same GIF. Markdown has no video, so it is HTML, with the
  path starting `../`: each page is served from a folder of its own, and
  MkDocs does not fix paths in HTML as it does in images.

        <video src="../media/whats_new/feature.mp4" autoplay loop muted playsinline></video>

  Leave a blank line before and after it. Add `controls` to it, and drop
  `autoplay loop`, for a walkthrough people should start themselves.

Both are as wide as the page at most. Keep each to a few MB, 960 pixels
wide is plenty, and nothing of your machine should show in them: no file
paths, user names or other projects.

To make an MP4 from a screen recording, or a GIF from the MP4, with
[ffmpeg](https://ffmpeg.org):

```
ffmpeg -i recording.mov -vf "scale=960:-2,fps=24,format=yuv420p" -c:v libx264 -crf 26 -an -movflags +faststart feature.mp4
ffmpeg -i feature.mp4 -vf "fps=12,scale=960:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" feature.gif
```

# Publishing

`mkdocs gh-deploy`


