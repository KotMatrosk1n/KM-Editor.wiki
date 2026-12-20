# Legends Z-A Title Card

Use **Title Card** to change the lettering in the opening cinematic. The replacement applies to all game languages.

## Change The Lettering

1. Validate a Legends Z-A project with a writable Output Root.
2. Open **Title Card** and choose **Start Editing**.
3. Enter **Replacement lettering** and check the preview. Try a short word such as `KALOS`.
4. Choose **Stage**, review the transition archives in [[Changes and Apply]], and apply the plan.
5. Reopen Title Card to see the lettering from your output.

## Match the original size and spacing

Enter your own text first. **Assign Original** keeps it and applies the English title's lettering, size, and spacing. **Restore original** brings back each language's own artwork.

The game stores an image. KM Editor measures the English letters and the gaps between pairs on that image. Flat capitals are 38 pixels tall at the original size. Letters and pairs missing from the artwork use approximations. Long titles shrink to fit, so check the preview even after assigning the original style.

## Choose another font

Under **Typography**, set the size from 8 to 96 px and letter spacing from 0 to 48 px. Montserrat ExtraBold, Bebas Neue, Cinzel Bold, Orbitron Bold, Press Start 2P, and Noto Sans Bold come with KM Editor.

You can also choose an installed Windows font or import a TTF, OTF, WOFF, or WOFF2 file up to 32 MB. Imported fonts stay available until you close the editor. Check the preview for characters that need a fallback font. The staged change includes the rendered image, so players can use the mod without installing the font.

## Output

KM Editor updates the lettering in `ui/data/transition/transition_title_00.arc` and the supported language variants, such as `transition_title_00_eng.arc`. The plan updates ten archives and preserves unrelated resources. When the rendered lettering matches the original English image, KM Editor reuses the original compressed lettering, outline, and blur.

Related guides include [Legends Z-A Overview](Legends-Z-A-Overview) and [Main Mission 20](Legends-Z-A-Main-Mission-20).
