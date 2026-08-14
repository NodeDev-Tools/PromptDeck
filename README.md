========================================================
  PromptDeck  v1.0
  by NodeDev Tools
  A control panel & prompt studio for Stable Diffusion
  (Automatic1111 / Forge / Forge Neo)
========================================================

Organize prompts, LoRAs, seeds and full generation presets,
generate images (txt2img + img2img/inpaint) and manage your
model collection - all from one window. Stable Diffusion
runs as the engine in the background.


HOW TO START
------------
1. Double-click  PromptDeck.exe
   (opens in its own window - no browser needed, no Python
    needed - everything is built in)
2. On the FIRST run the Settings window opens by itself:
   - pick your language (9 available)
   - choose your Stable Diffusion folder with the folder
     button, then press "Scan models"
     (you can pick the TOP folder - PromptDeck finds the
      "webui" sub-folder on its own)
   The folder is remembered as soon as the scan succeeds.
3. Click the status pill in the header to start Stable
   Diffusion - it turns yellow while starting and green
   when connected. With "background mode" on, SD won't open
   any browser tab; with "close on exit" on, its console
   closes together with PromptDeck.

PromptDeck detects which engine you are on (A1111, Forge or
Forge Neo) and only offers what that engine actually has -
so a section you cannot see is one your build does not
support, not something that is broken.


THE FOUR TABS
-------------
- txt2img   : prompt, settings and every feature block.
- img2img   : the same, plus a source image, four modes
              and the drawing editor.
- PNG Info  : drop any generated picture to read its
              settings, then send them to txt2img/img2img
              or save them as a preset.
- Prompts   : describe your idea in your own language,
              translate it to English and pick matching
              tags from a database of real booru tags.

Each tab keeps its own state, its own undo history and its
own prompt - and all of it survives closing the app.


WHAT'S INSIDE
-------------
- GENERATION QUEUE : every "Generate" click adds a job.
  Queue several jobs (txt2img, img2img, batches - mixed),
  watch the live preview while they render, open any row to
  see its full prompt, cancel one job or all of them. Every
  finished picture is saved to disk immediately, so
  cancelling never loses what is already done.
- img2img modes : inpaint / sketch / inpaint sketch with a
  fullscreen editor (brush, zoom, pan, undo/redo,
  customizable hotkeys), plus Outpainting and a batch mode
  that runs a whole folder through img2img.
- ControlNet : multiple units, preprocessor + model lists
  read from your SD, preview map button, and a POSE EDITOR -
  draw an OpenPose skeleton from scratch or over a photo.
- MY CATALOG : your checkpoints, LoRAs, VAEs and embeddings
  as a card gallery - preview, base model, size and trigger
  words. Two update buttons: one refreshes the category you
  are looking at, the other does all four in one pass.
  Send any card to txt2img / img2img in one click.
- BROWSER : Civitai and Civitai Red as tabs inside the app,
  with address bar and back/forward. Downloads ask where to
  save and remember the folder.
- PROMPT TOOLS : tag autocomplete, Ctrl+wheel (or Ctrl+Up/
  Down) weights, live token counter with highlighting, and
  wildcards {a|b} / __lists__ (with Batch count above 1 each
  image becomes its own job with its own draw). Each one can
  be switched off in Settings -> Extra features.
- Feature blocks : Hires fix, Refiner (SDXL), ADetailer,
  Restore faces, Tiling, variation seed, X/Y/Z plot.
  The X/Y/Z axis list is read from your own engine, so it
  always matches the version you are running.
- FORGE NEO extras : "Never OOM" (trade a little speed for
  never running out of VRAM), MultiDiffusion for img2img,
  and Torch Compile where your build supports it. They
  appear only on engines that have them.
- LAUNCH PARAMETERS (Settings tab) : the speed and memory
  flags PromptDeck adds when IT starts Stable Diffusion -
  --sage, --xformers, --highvram, --lowvram and so on, with
  a short explanation of each and the ones recommended for
  your engine pre-selected. These are passed to SD when it
  is started; they are NOT written into your webui-user.bat,
  and flags you already have in that file are shown as
  already-on and left alone. (The single thing PromptDeck
  does add to that file is --api, which it needs to talk to
  SD at all - your own flags are kept and the file is backed
  up first.)
- Upscale : open any result in the viewer and press Upscale.
  Choose the upscaler model and the multiplier (1x-8x) and
  see the resulting size before you run it; your last choice
  is remembered, including after a restart.
- Tools : recognize the prompt of any image (CLIP /
  DeepBooru tags); prompt undo/redo (Ctrl+Z / Ctrl+Shift+Z).
- Presets : saved setting snapshots (sidebar). Send them
  to txt2img or img2img with one click.
- Library : reusable LoRAs (auto <lora:...> tags + saved
  prompts that are applied at generation time), Seeds and
  free-form Notes.


USING WITH STABLE DIFFUSION
---------------------------
- PromptDeck talks to a running Automatic1111 / Forge /
  Forge Neo through its API. When it launches SD for you it
  makes sure --api is present in your webui-user.bat: the
  file is backed up first, your own flags are kept, and
  multi-line flag lists are preserved.
- ControlNet and ADetailer need those extensions installed
  in SD (ControlNet is built into both Forge builds).
- Outpainting needs the "Outpainting mk2" script, which
  A1111 and Forge ship and Forge Neo does not.
- VAE selection works on all three: on Forge and Neo the
  panel translates it into the module list those builds
  expect.


ONLINE FEATURES (optional)
--------------------------
Generation is fully local. Three extras use the internet
and are clearly marked in Settings -> Extra features:
  - Civitai metadata for My Catalog (sends file hashes to
    identify your models),
  - the tag database used by tag search / autocomplete,
  - the prompt translator.
Turn them off and the rest of the app keeps working. The
built-in browser is a browser - it goes online by design.


WHERE YOUR DATA IS
------------------
Everything lives in a  data  folder right next to
PromptDeck.exe (library.db + settings.json + browser
profile). The exact path is shown in Settings -> Data
folder, with a button to open it. Generated images go to
outputs/ next to the app by default (changeable in
Settings).

** WHEN YOU UPDATE the app: keep the "data" folder. **
Just replace PromptDeck.exe next to it; don't delete data.
Your presets, libraries, notes and settings carry over.
To move PromptDeck elsewhere, copy the data folder too.

Browser eating disk space? Settings -> Extra features ->
Civitai card has "Clear cache" (keeps you logged in),
"Cache + logins" and "Full reset".


REQUIREMENTS
------------
- Windows 10 / 11 (uses the built-in Edge WebView2 window)
- Automatic1111, Forge or Forge Neo for generating.


SUPPORT
-------
Made by NodeDev Tools.
Thank you for your purchase - enjoy creating!
========================================================
