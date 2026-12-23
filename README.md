# Berry Duet

The mouse has the last strawberry. The red panda has the longer reach. Watch the center of the cake when their paws meet.

![A red panda in teal stripes and a mouse in gingham finish a strawberry cake in a sunny bakery](preview.gif)

[Play the stereo short](demo.mp4) · [Celebration still](example.png) · [中文](README.zh-CN.md) · [Bilingual shot directions](prompts.md)

## Take the scene apart

Download the raw [index.html](index.html) and open it in a browser, even offline. Choose **Kitchen**, enable **Sound** and press **Play**. Tap the scene to pause, scrub with the frame slider and use **Save PNG** for the current view. **Ta-da!** jumps to the celebration.

Three more buttons save separate 1280 × 720 reference images. They work at any point in the film.

| Button | File | What to keep |
| --- | --- | --- |
| 1 · Panda | 1-panda.png | White eyebrow patches, striped tail and teal apron |
| 2 · Mouse | 2-mouse.png | Round pink ears, whiskers and gingham |
| 3 · Room | 3-kitchen.png | Window, copper pans, counter and a cake with an empty center |

The character sheets show the upper bodies on a cream background. Keep them in that order if you try the [three-image exercise](prompts.md). Compare the hands at 3.33 seconds with the landing at 6.25 seconds.

## Show the change

Use [Kitchen](before.png) and [Celebration](after.png) in [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=berryduet&utm_campaign=before-after-studio&utm_content=before-after-studio). Select **Side by side**, open **Adjust individual images**, and use the contain option to keep both bakers in view. Export a 1920 × 1080 PNG. The site handles the still layout. Animation and reference export run locally.

## Source and limits

[siraxe’s experimental H3 DopeRef Fusion adapter](https://huggingface.co/siraxe/h3_doperef_fusion) tests combining subjects and a setting from separate references. Its author identifies [CCP6/DopeRef](https://huggingface.co/CCP6/DopeRef) as the training base. Check the upstream terms and input conventions separately before any model use.

This 10-second, 24 fps short is hand-coded Canvas animation with a synthesized Web Audio score. We tested the local player and its exports. We did not run the adapter, measure identity retention or bundle any model assets. [MIT](LICENSE) applies to the original files here.
