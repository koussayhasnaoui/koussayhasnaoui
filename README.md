<a href="https://koussayhasnaoui.github.io/"><img src="assets/banner.svg" width="100%" alt="Not the plan. The fix."></a>

I make motion for a living, and I build **After Effects panels** and **local AI apps** that take the repetitive work out of it.

**[See the interactive portfolio](https://koussayhasnaoui.github.io/)** · [Motion work](https://koussay-motion-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/hasnaoui-koussay-894805355/) · [Email](mailto:koussayhg@gmail.com)

## Visual Lab

**Pulls a finished poster apart so it can move.**

<img src="assets/visual-lab.gif" width="100%" alt="A flat flower shop poster next to the six separate layers Visual Lab split it into">

Give it a flat image and it separates the text, shapes, photos and background, rebuilds what was hidden behind each one and saves a layered PSD. It also generates images. Everything runs on my own PC.

`Python` `ComfyUI` `SDXL` `BiRefNet` `SAM` `LaMa`

## Product Pipeline

**Small, messy photo in. Big, clean cutout out.**

<img src="assets/product-pipeline.gif" width="100%" alt="A 394 pixel photo of flowers, the 2884 pixel transparent cutout made from it, and the cutout placed in a new scene">

Drop in a folder of images and it upscales each one, removes the background, crops to the subject and saves a transparent PNG. A before and after slider makes checking quick.

`Python` `Real-ESRGAN` `BiRefNet` `ONNX`

## Sticker Maker

**One Excel brief becomes a set of print files.**

<img src="assets/sticker-maker.gif" width="100%" alt="A brief with three sizes, the sticker laid out for each size, and the white ink mask for each one">

It reads the sizes and languages from the brief, lays the design out again for each shape, draws the white ink mask and builds the InDesign file and print PDF. Then it checks that the mask matches the artwork.

`Python` `InDesign` `ExtendScript` `Excel`

## Path Reveal

**Turns flat lettering into a handwriting animation.**

<p align="center"><img src="assets/path-reveal.gif" width="504" alt="The words Joyeux Noël drawing themselves on, stroke by stroke"></p>

It finds the pen strokes in a PNG or shape layer, matches the brush to the ink and builds the reveal in After Effects. Every stroke can be reordered, reversed and retimed.

`After Effects` `JavaScript` `ExtendScript`

## Taw Yaw

**A stopwatch that writes the work report for you.**

<img src="assets/taw-yaw.gif" width="100%" alt="The Taw Yaw stopwatch running, a paused session with notes, and the finished session record">

Each pause closes a segment and asks what you just did. At the end, one click turns the session into a clean image you can send. The data stays on the device.

`Electron` `React` `TypeScript`

---

### More After Effects panels

| | |
|:--|:--|
| **AI Asset Processor** | Removes a background, upscales if needed and swaps the result into the same layer |
| **Color Pulse** | Alternates, flickers, breathes or cycles colour across a whole stack of layers |
| **AE Copilot** | Prototype assistant that proposes edits from a written request, for you to approve |

<sub>**Also built:** Promo Generator (spreadsheet to After Effects) · Glass Studio · Clipboard OCR · Resize & Fit</sub>

<sub>**In progress:** LocalVideoStudio (local text-to-video app) · Catchup (class catch-up prototype for students) · Tikra (digital goods store) · Skon (personal companion app) · a gym website concept</sub>

<sub>**How I build:** I design each tool, direct AI coding assistants (Codex and Claude) to write it, then use it on my own work.</sub>

<sub>**About the demos:** the flower shop and the work session are made up. The layers, cutout, sticker layouts and app screens are real output from the tools.</sub>
