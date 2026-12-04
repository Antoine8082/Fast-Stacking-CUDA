# FS-CUDA — changelog

User-facing notes, newest first. The in-app updater fetches this file from the
public repo and shows every section newer than the version you are running, so
each heading must start with `## <version>` and sections must stay in
descending version order.

## 1.13.1

**Denoise: no more patchy sky.**

On a large crowded field (a 1445-frame M27), the 1.13.0 denoised copy turned
the background into flat patches with hard colour edges between them. The fine
grain was removed but the coarser noise (8-32 px) was left untouched, and
without the grain to hide it, it showed as blotches.

The denoiser now cleans every scale evenly: what noise is left keeps its
natural texture, just weaker. On that M27 sky, sharp colour changes between
neighbouring pixels are down 32% and the patches are gone at a strong
PixInsight stretch. Faint detail is kept as before.

New measured figures (100 frames against a 1089-frame master as the truth):
at the default strength 0.70 the grain drops to 43% and 82% of the faintest
galaxies' light is kept; colour error -42% at the default colour strength
2.00. The tooltips and the guide carry the full table.

- The HISTORY lines written into the _denoised file are now wrapped instead of
  cut at 64 characters.

## 1.13.0

**New: Denoise option -- a denoised copy of your master, from noise measured
on your own frames.**

Tick **Denoise (extra file)** in Options and Save FITS writes
`<name>_denoised.fits` beside the master. The master itself is never changed.

While the frames are stacked, FS-CUDA builds two half-stacks (even frames,
odd frames). Their difference is pure noise with exactly the master's
character, so the noise is MEASURED pixel by pixel -- thin edges, bright
nebula and all -- instead of guessed from the finished picture. Stars and
everything clearly above that noise are protected; the rest is smoothed.
Colour masters are denoised as brightness and colour separately, because
one-shot-colour noise is mostly coarse colour blotches.

Measured on 100 frames against a 1089-frame master as the truth, at the
default strength 0.70: grain down to 63%, 83% of the faintest galaxies'
light kept, colour error -60% at the default colour strength 2.00. Judged on
same-stretch crops of three targets as well as on the numbers.

- Two sliders: **Denoise strength** (brightness) and **Colour noise**.
- **Show denoised (same stretch)** under the preview flips between the two
  at exactly the master's stretch.
- LRGB batches get one denoised copy per filter.
- About 8 s on a 9 MP colour master. Needs 16+ frames and no drizzle.
- Part of the Phase-2 quality features.

Also: the sigma-clipping loop now stops as soon as it has converged --
about 10 s less on a 1089-frame stack, same master quality.

## 1.12.64

**Consistency now judges each filter on its own in a mono/LRGB batch.**

Filters do not share a star width: blue is usually the softest, luminance the
sharpest. The Consistency cap was computed over every filter of a batch pooled
together, so it cut blue frames for being blue and let luminance off lightly.
Measured on M20 at strength 8: the pooled cap dropped 31 of 126 blue frames
(25%) and 6 of 100 luminance frames; judged per filter it drops 13 and 16 --
the frames that are actually wide FOR THAT FILTER. The line under the slider
now shows one cap per filter, tagged [L], [R], [G], [B].

The drift warning had the same fault. A batch's frames are listed filter after
filter, so a softer blue channel at the end read as a session "drifting
softer". It now reads each filter's own sequence and names the filter.

A single colour stack is unchanged.

## 1.12.63

**Two quality faults fixed -- both found by checking an outside review.**

**Per-pixel weight is gone, and it was costing you signal.** It weighted
every pixel by a noise estimate taken from that same pixel's reading, so a
reading that happened to be low counted for more. The stack came out biased
low: measured on two sessions, it removed 5 to 7% of the real signal in stars
and nebula, in every colour, and the matched-star SNR was 5% lower with it on
(M57 1089 x 5 s and M27 1193 x 10 s). It was on by default. The option is
removed; weighting stays per frame (Noise or PSF signal), and a setting saved
with it ticked is simply ignored.

**Colour sessions without flats were losing up to two thirds of their
signal-to-noise.** The RCD debayer rebuilds red and blue as a ratio to green.
On frames calibrated without a flat, the colour channels keep their raw
imbalance and the dark-subtracted sky sits close to zero, where that ratio
turns noise into wild values. On M57 (740 x 3 s, darks but no flats) the
master's star SNR goes from 157 to 421 and its pixel noise drops 2.5x; the
same night's 1089 frames stacked without their flat gain 5%. Masters made
WITH a flat are unchanged, byte for byte: there the plain ratio measured
slightly better, so it is kept.

Also in the manual: dark flats go in the Biases row (it is only ever
subtracted from the flats).

## 1.12.62

**Default stacks are 27% faster. The master is byte-identical.**

Every default run builds two complete masters -- one per alignment model --
only to keep the sharper one. On 1089 frames that second master was 44% of the
run, and on that session it decided a 0.09% tie. Stacks of 300 frames or more
now judge the two models on an evenly spaced 128-frame probe, then build only
the winner at full depth.

Validated before it became the default: on nine datasets (colour and mono, 74
to 1089 frames, six targets) the probe reached the same verdict as the full
comparison every time -- 22 out of 22 -- including both sets where the
quadratic model genuinely wins. Measured on 1089 frames: 226 s to 166 s, with
the saved master identical pixel for pixel. Smaller stacks keep the full
comparison, which is quick for them.

## 1.12.61

**Biases for monochrome and LRGB -- and the bias was being thrown away.**

The monochrome panel had no Biases row: Lights, Darks and Flats per filter,
and nothing for the bias. It has one now, shared by every filter, because a
bias is a zero-length read fixed by gain and offset alone -- it depends on
neither the filter nor the exposure, which is the same reason Darks Light is
shared while the narrowband darks are not. Session subfolders inside it match
by name like every other calibration folder.

Two faults came with the missing row. The batch worker built a job per filter
and copied the dark but not the bias, so a bias never reached the stack at
all. And the colour panel's Biases field was feeding monochrome runs from a
row that was not on screen -- an invisible control changing a result. Both
fixed: the row is drawn where it applies, and the bias now travels with the
filter it belongs to.

## 1.12.60

Two explanatory lines removed from the monochrome panel -- "One lights folder
and one flat per filter." and "R+G+B are combined into one colour master".
The filter rows underneath already say the first, and the second described
something that simply happens. Less to read, nothing lost.

## 1.12.59

**SuperPixel no longer closes the program -- and a second bug it was hiding.**

SuperPixel together with Normalize or Reject trails crashed FS-CUDA with no
message. Both pre-passes built their reference frame at OUTPUT size and then
filled it with the RAW frame: under SuperPixel that is four times too much
data for the buffer. RCD could never show it, because there the two sizes are
the same. Fixing the crash uncovered a quieter fault underneath: both sparse
samplers handed raw geometry to a routine that reads the debayered image, so
SuperPixel masters were normalized from the wrong rows. Three permanent tests
now hold SuperPixel byte-identical to the reference engine, with trails and
normalization on.

**A folder now means that folder and everything under it.**

Lights, Darks, Flats and Biases are all searched recursively, so a capture
tree -- SharpCap writes <target>/<date>/Capture/<time>/rawframes -- works when
you point at any level above the frames. What sits directly in the folder you
picked is taken as you gave it; what the search finds deeper is checked first
and skipped if it is calibration, an already-stacked master, or a
floating-point result, so selecting a whole session never stacks your darks,
flats or a previous run's output.

**One way to organise a filter batch, not two.**

"One folder, split by FITS FILTER header" is gone; a folder per filter is all
there is. Recursion makes it enough on its own -- a filter's folder can hold
night subfolders and resolve itself -- and one clear rule beats two the user
has to choose between. The command line keeps --lrgb-auto for a folder that
genuinely mixes filters.

## 1.12.58

**The frame cap rises from 10,000 to 50,000.**

SER input makes 5-second sessions ordinary, and one 4-hour night at 5 s is
already ~2,900 subs -- ten nights blew straight past the old cap. The limit
was a tested envelope, not physics; the real ceilings behind it are honest
and remain: GESD rejection tops out below 60,000 frames by construction, and
a small GPU may refuse a huge stack with "too many frames for this VRAM",
which falls back to the streaming engine. RAM stays flat regardless -- raw
frames spill to disk as they always have.

Proven end to end at 12,000 frames from a single SER container: read,
measured, both registration models built and judged, integrated -- with
noise falling exactly as the square root of the frame count predicts.

## 1.12.57

**SER videos stack natively.**

A `.ser` capture (SharpCap, FireCapture) counts as all of its frames: put it
in the Lights folder -- or a whole folder of them, or night subfolders of
them -- and every frame registers, weights and integrates exactly as a
folder of FITS subs would. Built for short-exposure deep sky, where one
video is thousands of subs. SER darks and flats work the same way; mono and
Bayer videos are supported, 8..16 bit; RGB (pre-debayered) video is refused
with a clear message, like every debayered light.

A SER file carries no exposure card. When the video has its timestamp
trailer, the exposure is estimated from the spacing of the frames and
labelled as an estimate in the saved header; without one, the Result panel
simply shows no exposure line.

Verified in a permanent test: the same pixels through the SER path and
through FITS files build byte-for-byte the same master.

## 1.12.56

**Filter batches get the judged registration and the trade report -- and the
per-night report now ends with a plain suggestion.**

Mono/LRGB batches were the one path still stacking each filter with a single
unjudged registration model and no depth/sharpness report. Each filter now
runs the same two-model judgement and trade measurement an OSC stack gets
(cheap: the filter's frames are read and measured once and shared across
every pass), and a sharper measured block is saved as <name>_R_block.fits
beside the master.

When a night measures as a real cost, the per-night report now finishes with
a SUGGESTION line naming the exact subfolder to move out for the sharper
master -- or keep for the depth; both numbers stay above it. On the real
9-night project that built this, all three filters independently named the
same night (R -2.0%, G -1.1%, B -2.9% of star core).

Also tried and rejected the same day: prefetching the next filter's files
through the OS cache measured 109.0 vs 109.3 s -- no gain; the batch is
GPU-bound once the cache is warm. Removed rather than shipped dormant.

## 1.12.55

**The per-night report: what each night really contributed.**

A multi-night run now reports every night's frame count and median star
width, free. A night that stands apart from the rest is marked (suspect) and
MEASURED: a second master is built without it -- cheap, since the frames are
already read and measured -- and the star profile of both finished masters
decides. The verdict is a sentence with both numbers, never an action:
"without 04-23: core -2.0%, noise +4.6% -- the full stack is SOFTER;
consider the trade."

Measured on a real 9-night project the day it was built: one night's six
soft frames cost the red master 2% of star sharpness for 4.6% of depth --
a genuine choice, now visible. And the report's first synthetic test proved
the opposite case too: a night measuring twice the per-frame width left the
weighted master SHARPER with it in, because noise weighting absorbs soft
frames -- which is exactly why the verdict comes from the finished masters
and not from per-frame numbers.

## 1.12.54

Manual only. The plate-solve section now says it plainly, in both languages:
PixInsight's SPFC needs a run of PI's own ImageSolver on the master first --
FS-CUDA's embedded solution is correct (PI's solver confirms it to 0.1%),
but PI's spectrophotometry only trusts its own. Seeded by our header it
converges in seconds. Learned the long way on a real 9-night master.

## 1.12.53

**Plate solving survives a bad day at the Gaia service.**

The ESA catalogue server has been failing intermittently (one identical query
succeeded in 114 s, then errored minutes later). The fetch now retries three
times with a pause; when the service still refuses, the solve falls back to
the catalogue already cached on disk from an earlier save -- for the same
target that is exactly the right data -- and says so. And once the service
has given up, the remaining masters of the same save use the cache directly
instead of paying the full network wait again for each file.

## 1.12.52

**The first real multi-night export fixed four things it exposed.**

- **Save no longer freezes the window.** An LRGB export is up to four plate
  solves plus hundreds of megabytes of writes -- and the Gaia service was
  measured taking 114 seconds on a slow day. All of it now runs on its own
  thread with live status; the button reads "Saving..." until it is done.
  Network fetches also carry timeouts, so a stuck service can no longer hang
  a save indefinitely.
- **An LRGB save writes every per-filter master again.** R, G and B were
  skipped when a colour master existed, on the theory that they were "inside"
  it -- but the RGB's channels are cropped, registered and background-shifted
  copies. Flux calibration (SPFC) wants each filter's original grid with its
  own plate solution, and got nothing.
- **The header now tells the truth about multi-night calibration.** A grouped
  run wrote "master dark not used, master flat not used" while both were
  applied to every night -- alarming, and false. It now reads APPLIED and
  names the number of nights.
- The manual states the naming rule explicitly:
a night's flat (and dark, and bias, when kept per night) is matched by a
subfolder with EXACTLY the same name as the Lights subfolder, and frames
directly in the calibration folder are the shared fallback for nights
without one. Both languages.

## 1.12.51

**Fix: "no frames to analyze" on a multi-night filter batch.**

With Frame selection on Manual, the review step resolved each filter's frames
with a flat folder listing, which is empty when the frames live in night
subfolders -- so the batch errored before stacking. The review list now
resolves through the same night scan the stack uses, and every frame finds
its night's calibration from its parent folder -- so reviewing and unticking
frames works across nights, and the mask lands on exactly the frames you
saw. Masters are unchanged: the fix run is byte-identical on real data.

## 1.12.50

**Multi-session now covers monochrome filter batches.**

Each filter's Lights folder may hold one subfolder per night, with the
filter's Flat folder matched night by night by name and the shared dark
serving every night -- so a whole multi-night LRGB project stacks in one
press, each night calibrated with its own flat, each filter integrated as one
stack. The batch reports what it found per filter ("R: multi-session, 9
nights: ...") before spending your time.

Validated on a real 9-night LRGB project: 227 frames of 300 s across three
filters, every frame stacked, per-night flats applied, channels aligned to
0.011 px on 1407 matched stars.

## 1.12.49

**Multi-session stacking: a target shot across several nights, in one press.**

Give Lights a folder whose subfolders are the nights. Every night is
calibrated with its own dark, flat and bias -- matched by a subfolder of the
same name under Darks/Flats/Biases, or shared when the frames sit directly in
the folder -- and everything integrates as ONE stack, so the rejection and the
per-frame weighting work across all nights at once. That is deeper than
combining finished masters, which is why it is built this way.

Nothing changes for a single-night run. The manual's "Preparing your frames"
section shows the folder convention, and the status line reports what the scan
found -- per-night or shared calibration, and how many frames per night --
before the stack spends your time. Verified two ways in permanent tests:
identical calibration through the multi-session machinery is byte-for-byte
the plain master, and a dust shadow that moved between two synthetic nights
is corrected by per-night flats where a single flat provably leaves it in.

## 1.12.48

**Stacking is about 20% faster. The master is byte-identical.**

A stack has always run its read-and-measure phase more than once: the two
registration passes each read every light from disk and re-detected its stars,
and the depth/sharpness report did it a third time on the nights it fires --
identical work, repeated. The passes now share it: the first pass keeps the
raw frames and the measurements, the later passes reuse them.

Measured on 200 real frames of 3008x3008: 22.8 s to 18.2 s, and the saving
grows with the stack (the shared phase is ~48 s of a 1000-frame run, paid up
to three times before). The output cannot change by construction -- the later
passes now read the same numbers the first pass produced instead of recomputing
them -- and this is verified: masters byte-identical on real data and in a new
permanent test.

## 1.12.47

The manual and a tooltip disagreed about when Defect fix stopped costing time.
The release history settles it: 1.11.9 moved it onto the fast engine, and
1.11.16 is where it measured free (3 min 32 s to 3 min 08 s, against 3 min 09 s
with it switched off). The manual now says 1.11.16, in both languages.

## 1.12.46

**The built-in manual is up to date again.**

An audit compared every line of the manual, every tooltip and the project page
against what the program actually does. The tooltips came out clean. The manual
had drifted in fifteen places, all now corrected in both languages: it still
described sliders that no longer exist, an LRGB batch checkbox that became
automatic, a "fully covered" Autocrop that is really 75 percent coverage, two
rejection modes where there are three, one frame-selection mode where there are
three, and stack times about five times slower than the program now achieves.
It also gained what it was missing: camera RAW files as input, the Biases
folder, the exposure and total integration time on the result panel, the
NCOMBINE and EXPTOTAL header keywords, and the depth/sharpness report with its
_block file.

## 1.12.45

Internal maintenance. No change to stacking, calibration or the saved master.

## 1.12.44

**Bias frames are supported -- and on dim flats they are the difference
between a working and a broken flat correction.**

A new Biases folder sits under Flats (--bias on the command line). Two rules,
both straight from calibration physics: the bias is subtracted from the flat,
so the vignette correction is computed on real signal rather than signal plus
pedestal; and when no dark is given at all, the bias serves as the dark --
which is exactly what a bias is, a zero-second dark. When your darks match
your lights, the lights are not touched: a matched dark already contains the
bias, and removing it twice would be wrong.

Measured on a real DSLR session whose flats sat just above the sensor
pedestal: leaving the bias inside the flat injected a 43 percent
corner-to-centre gradient into the master; with the bias folder filled the
same stack came out at 5 percent. If your flats are bright, the difference is
small -- if they are dim, it is everything.

Leave the folder empty and nothing changes.

Also tidied on request: the result panel no longer repeats the frame count in
a coloured status line -- the structured lines below carry it once.

## 1.12.43

**DSLR camera RAW files can now be stacked directly -- Canon CR2 validated end
to end, with CR3, Nikon NEF, Sony ARW and DNG accepted by the same decoder.**

Point the Lights, Dark and Flat folders at your camera's RAW files exactly as
you would at FITS: they are decoded to the same untouched sensor mosaic the
16-bit FITS path uses, calibration and stacking behave identically, and the
master is written as FITS as always. Exposure, ISO, camera model, date and the
colour pattern come from the file into the master's header, so dark matching,
the exposure totals and NCOMBINE/EXPTOTAL all work unchanged. Validated on a
full Canon EOS 40D session -- 134 lights with darks and flats -- through
stacking and plate solving (390 stars, RMS 0.97").

Two things a DSLR cannot tell us, handled honestly: the pixel size is filled
from a table of the camera models common in astro (the file format has no
field for it), and the focal length -- which the camera does not know when a
telescope replaces the lens -- is typed once and remembered.

Fixed while validating: decoding several RAW files at once corrupted frames
nondeterministically on the test machine, so decoding is serialized -- two
identical stacks are now byte-identical. X-Trans and Foveon sensors are
refused by name rather than debayered wrongly.

Also: when a plate solve fails or is skipped, the message now shows in ORANGE
on the result panel instead of hiding in grey text.

## 1.12.42

**"Match channel sharpness" is removed.**

It never sharpened anything: it blurred the sharper colour channels out to the
widest one, trading real resolution for cleaner star colour. The channels now
always keep their full detail, and the combine still warns when they differ
enough to put a coloured halo on bright stars -- that halo is the data (filters
shot in different seeing) and is best handled in processing, where it can be
done with masks and without giving up detail everywhere else.

## 1.12.41

**The Consistency slider now drives the mechanism that was measured to help:
a one-sided cap on star width. The symmetric band is gone.**

The old band dropped the softest AND the unusually sharp frames, on the theory
that a stack wants frames of one width. Measured on the same stars across
three filter masters, that theory lost: the band made two of the three masters
worse, while a one-sided cap -- drop only what is wider than the session
allows, never anything sharp -- improved all three. The slider keeps its
strength scale (higher = stricter) and its advice line now states the cap in
pixels and the exact number of frames your setting keeps.

On a drifting session the orange warning now says the honest thing: leave
Consistency off and trust the automatic depth/sharpness report, because
per-frame readings can invert -- the frames that read sharpest can stack
worst -- and only finished masters cannot be fooled.

## 1.12.40

**The result panel now shows the exposure: per frame, and the whole stack's
total integration time.**

Read from the frames themselves, and for a filter batch the total is the sum
over every filter's own exposure and frame count -- when the filters were shot
at different exposures, the per-frame number honestly says "mixed" rather than
pretending one value fits all.

The same numbers are written into the master's own header as proper keywords:
NCOMBINE (the frame count other software already reads) and EXPTOTAL (the
summed exposure in seconds). A combined colour master carries the sum across
its three channels. EXPTIME stays the per-frame value, because photometry
tools calibrate against it.

Also fixed: the command line had lost its Best-registration default in the
1.12.39 reshuffle -- it now stacks both models by default like the app, with
--no-best-map to opt out.

## 1.12.39

**PSF sharpening is gone, and masters are saved exactly the way your camera
framed them.**

The sharpening experiment ends: its star gains were real, but so was the noise
grain it put into deep colour masters, and the two are physically the same
operation. Rather than leave a trap on the panel, the option is removed.
Masters come out of the stack untouched, as they always did before -- your
processing software is the right place for deconvolution, applied with masks
where you choose.

Masters are also stored in the camera's own orientation again, so every master
matches its subframes and your older stacks. The trade, made knowingly: the
embedded plate solution uses the camera's mirrored parity, so a photometry tool
that demands standard parity needs its own plate solve first -- the one-click
step that always worked.

## 1.12.38

**Sharpening is opt-in again. The measurement that decided it is in the
tooltip, both sides of it.**

With the sky repaired, one honest cost remained, and a side-by-side of two
finished M104 masters measured it precisely: deconvolution leaves the sky's
amplitude and every colour ratio untouched (halo photometry identical to three
decimals), but it sharpens the noise GRAIN about 45 percent -- and because each
channel's grain is independent, a deep colour master reads it as fine colour
speckle at 1:1. The star gains are equally real: cores 21-36 percent tighter,
tilted-filter asymmetry straightened 2.5x. Both effects are the same operation;
no guard can keep one and drop the other.

So the choice is yours again: the "PSF sharpen (deconvolution)" checkbox is
back, off by default, with the trade stated in plain numbers. Narrowband and
star fields love it; deep colour masters you will stretch hard may not.
Sky-standard orientation, Best registration and the depth/sharpness report are
unchanged.

If you stacked on 1.12.35-1.12.37 and the sky texture looks granular, re-stack
without the option -- or keep it, if the tighter stars matter more to you.

## 1.12.37

**Sharpening no longer damages colour masters. If a recent master showed violent
colour noise or tinted corners, this was ours -- update and re-stack it.**

The sharpening step prepared each channel by clipping everything below the
channel's MEDIAN background. On a flat, deeply-stacked test field that was
invisible, which is how it survived validation. On a real colour master it
flattened the lower HALF of the sky -- in each channel differently -- and the
moment the screen stretch touched the image, the sky exploded into colour
mottling with tinted corners. The report and the picture that exposed it were
a user's M104.

Two changes, both verified on that same M104 by rebuilding it and LOOKING at
it, not only measuring: the sky is flattened with the same smooth background
model normalization trusts before the iteration and restored verbatim after,
and the remaining pedestal is taken at the 0.5th percentile so the entire sky
distribution passes through intact. The repaired master is visually identical
to an unsharpened stack of the same data -- except the stars, which keep the
full sharpening (star cores on the narrowband test: 5.46 to 3.95 pixels).
Measured against an identical run without sharpening, the sky now moves by
less than half an ADU anywhere in the field.

The lesson is now part of the process: sharpening validation looks at
stretched images, not only star measurements.

Also in this release: **Best registration is on by default.** Every stack now
builds both alignment models and keeps the measured winner, and the
depth/sharpness report runs on that winner rather than being skipped. The
checkbox remains for turning it off (--no-best-map on the command line) when
speed matters more than the last percent.

## 1.12.36

**A measurement bug that could quietly undo yesterday's sharpening is fixed.
Update if you are on 1.12.35.**

Every internal quality judgement -- the sharpening self-check, Best
registration's verdict, the depth/sharpness report -- scores a master by
fitting its stars. That scoring sampled stars in detection order, and a
sharpened master's detection list starts with thousands of faint stars the
lower noise newly reveals: the sample became faint junk, the score read
nonsense, and the self-check could revert a perfectly good sharpening -- on one
master it reported 9.1 pixels where the true bright-star profile measured 3.3.
All scoring now samples the BRIGHTEST stars, which keeps the sample physically
comparable between a master and any reprocessed version of itself. The
comparison tool had the same flaw in its fitted-profile table and got the same
fix.

Measured while validating this: with sharpening on, the choice between the two
registration models no longer matters -- on the dataset where the flexible
model used to win by 0.9 percent, the two now land within 0.15 percent of each
other. Best registration stays available for the cases where sharpening steps
aside, and stays off by default: doubling every run for a measured tie is not
a default.

## 1.12.35

**Both of yesterday's tools now run by themselves, and their checkboxes are
gone.**

*PSF sharpening is simply how masters are finished now.* It costs a few seconds
and measurably improves the result, so it is always on -- guarded twice, and
both guards earned their shape by measurement. It steps aside on its own when
the star profile is already at the sampling limit (on one shallow master,
sharpening there turned a clean plate solve into fifty thousand false
detections -- that mistake is now impossible), and after running it re-measures
the master and keeps the result only if the star profile genuinely narrowed.
One detail discovered while testing the second guard: a sharpened master
suddenly shows THOUSANDS more stars, and that is not damage -- the background
noise drops so much that real faint stars cross the detection threshold. The
guard judges by the fitted star profile, never by counting. Command line:
--no-deconv to opt out, --deconv-iters to adjust.

*The depth/sharpness report runs automatically.* Detection is free; the second
stacking pass happens only when your session's own numbers justify one, and the
sharper block master appears next to the full one with _block in the name.
A pleasant discovery on the reference session: with sharpening on, the full
stack's extra depth converts into core sharpness, and the full master beat its
own best block on BOTH axes -- so the report said so and wrote nothing extra.
When the trade is real, you will have both files. Command line: --no-trade to
opt out.

## 1.12.34

**Two new quality tools: masters can sharpen themselves with their own measured
star profile, and a session's depth-versus-sharpness trade can be measured
instead of guessed.**

*PSF sharpen (deconvolution).* The master's star profile is fitted -- the same
fit the comparison tool trusts -- and the image is deconvolved with a kernel of
exactly that width. Measured on the 1089-frame reference stack: star cores 21
percent tighter; on a narrowband master, 36 percent. No ringing, background
noise reduced, star shapes preserved to within a few percent, and the plate
solve runs on the sharpened image. Skipped automatically, leaving the master
untouched, when the field has too few stars to measure a reliable profile.
Off by default; a checkbox, or --deconv on the command line.

*Depth/sharpness report.* When a night degrades -- drifting focus, worsening
seeing -- the full stack is deeper but softer than a stack of only the good
hours, and no measurement can choose for you: that is a preference. This option
measures it instead of guessing. It finds the point where the session's
character changes, stacks the frames before it as a second master, fits the
star profile of both, and reports both numbers; the sharper block master is
saved next to the full one with _block in the name, so you choose with both
files in hand. One detail worth knowing: the direction of the per-frame
sharpness numbers is NOT trusted, because it was measured pointing the wrong
way on a real session -- frames that measure sharpest can stack worst. Only the
two finished masters are believed. Off by default; a checkbox, or
--trade-report on the command line.

## 1.12.33

**Normalize is now close to free. The recommended quality setup runs almost
twice as fast, and the result is identical to the pixel.**

Normalize is the option that makes stacks measurably deeper, and it cost more
than the rest of the stack combined: on the 1089-frame reference set, a 91
second run became 218 seconds with it on. Profiling found two diseases, neither
of them the mathematics itself.

First, the background survey before stacking staged every frame through the
calibration pipeline about eighteen times -- once per stripe of the image --
because its working window was sized for a different job. It now stages each
frame once, and the curve fitting that used to hold everything up between
frames runs on a small worker pool while the next frame is already being
processed. The survey went from 98 to 13 seconds.

Second, applying the correction re-evaluated the reference sky model -- which
never changes -- for every pixel of every frame, in slow double precision. It
is now computed once per stripe and shared, and the per-frame model evaluation
does a sixth of its former work. That stage went from 21 extra seconds to 4.

The same 1089-frame run with Normalize: 218 seconds before, 102 now. Every
pixel of the result is identical, verified on the full set.

## 1.12.32

**Sky-standard orientation is now simply how masters are saved, and the two
panel title bars are gone.**

The orientation option lasted one version. Having seen both, the decision is
that masters always come out in the standard order: it is what every
coordinate-based tool expects, so flux calibration and plate-solved work in
other software just work, with nothing to remember to switch on. The checkbox
and the command-line flag are removed.

The "Stack" and "Master" title bars spent a row of space repeating what the
layout already says, so they are gone too.

## 1.12.31

**Masters are saved in your capture orientation again. The mirrored, sky-standard
form is now a switch, because the two cannot both be true at once.**

1.12.28 to 1.12.30 saved masters reversed into the FITS standard row order, which
is what made flux calibration work in other software. What that reversal also
does -- unavoidably -- is flip the PARITY of the plate solution, so the saved
image comes out a MIRROR of what the camera framed. That is one change, not two:
parity is geometry, and a solution cannot be un-mirrored while the pixels stay
put without the header describing an image that is not there.

So it is yours to choose, and the default is your camera:

- OFF (default): the master is stored exactly as captured. It matches your
  subframes, and every master this program made before 1.12.28.
- ON (the "Sky-standard orientation" option, or --sky-orientation on the command
  line): rows reversed into the standard order. Some photometry tools need that
  parity and will otherwise find your stars and pair none of them. The saved
  image is mirrored.

Turn it on for the tools that ask for it, and leave it off the rest of the time.
Four new checks pin both directions, including that the default round-trips to
the identical array and leaves the plate solution's parity untouched.

## 1.12.30

**The Stack panel is a proper left column now.**

It sits against the left edge, always the full height of the window, and follows
the window when you resize or maximise it. It can no longer be dragged out of
place or left half-height. The master image takes whatever width the column
leaves, so the two never overlap.

The column's width is still yours: drag its right edge, and the width is
remembered for next launch.

## 1.12.29

**Completes the fix started in 1.12.28. If you are on 1.12.28, update: it wrote
one header card that undid its own repair.**

1.12.28 corrected the real fault -- masters are stored in standard row order with
a matching plate solve -- and then added a card saying so, ROWORDER. That card
only restates what the standard already says, so it should mean nothing. It does
not: it is not part of the FITS standard, it is a convention each program
interprets for itself, and a program that acts on it can reorder the pixels
without reordering the solution, which puts the file straight back where it
started. Measured on two otherwise identical masters: without the card,
calibration succeeded; with it, the same failure returned.

So the rule is simply that we never write it. A file without it is governed by the
standard alone, and every program agrees on what it means. FS-CUDA marks its own
files with a private keyword instead, which other software is required to ignore,
purely so it can read its own output back unchanged.

Nothing else changed: the pixels and the plate solve are identical to 1.12.28.

## 1.12.28

**Masters are now written the way the FITS standard says, so other astronomy
software can use their coordinates. This fixes flux calibration failing on our
masters.**

The symptom was specific: a photometric calibration would find hundreds of stars
in the master and hundreds of catalogue stars in the same patch of sky, then
match none of them at all and stop. Plate solving the master again in the other
program made it work -- which was the clue, because solving does not change a
single pixel.

The cause was ours. A FITS file is defined to store its first row at the BOTTOM
of the image. FS-CUDA worked top-down internally, because every capture program
that feeds it does, and it never reordered rows -- so the master came out stored
upside down, and the plate solve, being measured in that same upside-down frame,
came out mirrored to match. The two errors cancelled for any program that reads
the array as it lies, which is why our own solver, and every check we had, saw
nothing wrong. A program that follows the standard got star positions reflected
about the middle row: up to 3500 pixels out, so essentially nothing could match.

Measured on the reported master: reading it as we wrote it, 645 of 1336
catalogue stars fell on a real star. Reading it by the standard, 4 did.

Masters now carry standard row order and a matching solution, and say so in the
header. Frames from other programs are untouched on the way in -- reordering
someone else's frame would change its colour pattern -- and a master written here
reads back identically, so nothing downstream in FS-CUDA shifts. Seven new
checks pin it, including that a foreign frame is still taken exactly as it lies.

Colour masters also no longer inherit a single filter's name from one channel;
an RGB image claiming to be Green was another thing that could send other
software down the wrong path.

Existing masters keep working in FS-CUDA. To use one for coordinate-based work
in another program, re-save it from this version.

## 1.12.27

**Settings really do survive now. A bug scrambled some of them every time they
were saved -- since 1.12.19 -- and it is fixed.**

The report that exposed it: language, "a folder per filter" and output binning
kept resetting. The cause was not the saving added in 1.12.26 -- it was older
and worse. The settings are stored by POSITION, and three recently added
options had been slotted into the middle of the internal list while the file
kept them at the end. Result: every save wrote a handful of settings into each
other's slots. Output binning received the mono switch's value, folder-per-
filter was overwritten with a constant, and the language toggled by itself.

The order is now consistent everywhere, and a new automated check compares the
three copies of that list on every build, so this cannot quietly return: adding
an option in the wrong place now fails the build checks with the exact rows
named.

One unavoidable note: values scrambled by past saves cannot be reconstructed.
After updating, check your options once -- they will stick from then on.

## 1.12.26

**Three simplifications, each backed by fresh measurement: the compact buffer is
now simply on, your settings survive closing the app, and the rejection choices
were put to the test.**

*Compact stack buffer becomes the normal way of working.* Since 1.12.19 it was a
checkbox; it has now been verified once more, on ten stacks covering every kind
of data available here -- colour, mono, narrowband, a meridian-flip session,
half-hour exposures. Star counts identical, star width and depth identical to
three decimals, no artefacts, in no direction. It saves roughly ten percent of
the stacking pass and lets larger stacks fit smaller graphics cards, so it is on
for everyone and the checkbox is gone. (For support: --no-half on the command
line forces the old path.)

*Settings now survive closing the app.* They were only saved when a stack ran,
so adjusting options and closing the window quietly lost the changes. Everything
the panel can change -- options, folders, focal length and pixel size -- is now
written when the app closes too.

*The rejection methods were measured against each other* on seven, forty-eight
and four hundred frames. Winsorized sigma -- the default -- won or tied at every
count; the often-repeated advice that GESD is better on small stacks came out
backwards here (3.5 percent LESS depth on seven frames); and Linear Fit cost a
quarter to half the depth wherever the sky drifted. The defaults stay exactly as
they are, now with numbers behind them. GESD and Linear Fit remain available for
the specific situations they exist for.

## 1.12.25

**A new option stacks your frames twice and keeps the sharper result -- because
we proved no shortcut can predict the winner.**

Aligning frames can use a simple model, or one that also corrects the slight
optical distortion every telescope has across its field. The correction sounds
strictly better; it is not. On some sessions it genuinely sharpens the master
-- star width 2.35 to 2.29 on one tested set, with star roundness matching the
best reference master available -- and on others it makes the master measurably
softer, for reasons that are invisible beforehand. We built five different
predictors from the star measurements themselves; on one dataset every single
one chose wrong, because the alignment statistics look PERFECT there while the
finished master comes out worse.

So the new **Best registration (2 passes)** option stops predicting. It stacks
your frames both ways, measures the star sharpness of each finished master with
a fitted profile -- an estimator checked against synthetic stars of known width,
where it reads 5.00 on true 5.00 -- and keeps the winner. On every set we tried
it chose correctly, including the one that defeated all five predictors. The
choice and both measurements are written into the saved file, so you can always
see what it decided and by how much.

It costs a second stacking pass, roughly doubling the run time, which is why it
is a checkbox and not the default. If your stars look slightly soft or stretched
toward the corners, this is the switch to try.

Command line: --best-map. The distortion model alone remains available as
--distortion, now applied per frame only where a held-out test supports it.

## 1.12.24

**Correcting yesterday: sky contrast matching is no longer applied on its own,
and the Normalize option turns out to be the most valuable switch in the panel.**

1.12.23 made contrast matching automatic. More measurement since then, against
frames registered by another program, shows that was the wrong call: wherever it
engaged it traded depth for star width, and it lost depth more often than it
gained it -- on two sets out of three, for about one percent of star width. That
is a preference, not an improvement, and the program has no way to know which
side of it you want. It is now off unless you ask for it (--norm-scale on the
command line), and when you do ask, it still declines on frames too similar for
it to matter.

The same measurements turned up something far more useful. On a 45-frame set,
switching **Normalize** on was worth about eight percent in depth -- more than
any other single option, and more than the difference between our master and the
one the same frames produced elsewhere. Normalize matches each frame's sky
background to the reference before combining; without it, a sky that brightened
during the session drags the whole stack. It is on by default in the panel, and
its description now says plainly what it is worth. If you stack from the command
line, pass --normalize.

Masters from 1.12.23 that did not trigger contrast matching are unchanged.

## 1.12.23

**When your frames differ strongly from one another, their sky contrast is now
matched automatically -- and the master records that it happened.**

Normalize has always matched each frame's sky LEVEL to the reference, so a
brightening sky does not wash the faint parts out. What it did not touch was
contrast: a frame shot through moonlight or haze carries stronger sky
fluctuations than a dark-night frame, and averaging the two as equals costs a
little depth.

With Normalize on, FS-CUDA now measures how much the frames differ and, when
the spread is real, stretches or shrinks each frame so its sky fluctuations
match the reference before combining. The frame's weight in the average is
adjusted with it, so a frame is never counted twice for the same reason.

It decides from your data because that is what the measurements said to do.
Tested across six datasets: on sessions mixing nights or fighting the moon it
buys a little sharpness and depth; on a single steady night it changes nothing
-- and forcing it on regardless made one steady set slightly WORSE. So it
engages only past the spread where it was seen to pay, filter by filter for
RGB and narrowband sets, and the same way for colour cameras.

You can tell whether it ran: the master's FITS history reads
"options: ... normalize sky-scale" when it did. Nothing to configure; there is
deliberately no checkbox. Command-line users can force it with --norm-scale or
forbid it with --no-norm-scale.

Masters from a single steady night come out identical to 1.12.22, to the byte.

## 1.12.22

**Each filter's master now gets its own sky coordinates. Before this, an LRGB
set without an L filter produced nothing another program could flux-calibrate.**

Plate solving writes the sky coordinates into a master so other software knows
where the picture points. FS-CUDA did that for the combined colour master, but
not for the individual filter masters saved beside it -- the R, G and B files.

That went unnoticed while sets included an L filter, because there was always a
colour master to work from. On a set of R, G and B only, the colour master was
the single file with coordinates in it, and the calibration steps that matter
for mono data run on each filter separately. Every file needed was missing them.

Each filter master is now solved in its own right. This is not the colour
master's solution copied across, and it must not be: every filter is stacked
against its own reference frame, so the three sit on slightly different grids.
Measured on the set that turned this up, they land about six pixels apart -- a
borrowed solution would put every star in the wrong place while looking
perfectly correct. They all point at the same patch of sky, so the star
catalogue is fetched once and reused, and the extra work is a few seconds per
filter at save time.

Verified on that set: red, green, blue and the colour master each solved, on
355 to 362 stars, all four to within about 0.7 arcseconds.

*Also fixed, in the command-line tool:* an LRGB run there never plate solved
anything at all, and the solve did not account for SuperPixel debayering or
output binning -- either of which changes how much sky one pixel covers, and
either of which made a solve fail for reasons that were hard to see. Both paths
now take that figure from the same place, so an option added later cannot
quietly break one of them again.

## 1.12.21

**The advice on frame weighting now tells you what PSF signal costs, not only
where it wins.**

The tooltip on the Weighting setting said that PSF signal wins on a short steady
session, and left it there. Retested on four sessions rather than the two it was
built on, that claim holds -- but it was only half the picture, because the
sharpening is never free.

    session            sharper by     noisier by
    7 x 1800s              1.0%          2.1%
    48 narrowband          3.1%          2.1%
    107 filtered           3.8%          1.2%
    400 with drift         none          2.3%

So PSF signal sharpens a short, steady session by a few percent, gains nothing
at all on a long drifting one, and costs about 2% more background noise every
time. The tooltip now shows this and says plainly that the choice is sharpness
against depth.

The default is unchanged, and deliberately so. Switching it for you would trade
depth for sharpness on every short session without asking. The panel already
tells you which of these regimes your frames are in once they have been
analysed; the choice stays yours.

## 1.12.20

**You may now share FS-CUDA freely.**

Until this release the licence asked you not to host or mirror the program, and
to send people to the official download instead. That restriction is gone. You
may copy it, put it on your own site, hand it to your astronomy club, or include
it on a disc for a star party, without asking permission first.

The conditions are the obvious ones: pass it on complete and unmodified, with
the licence alongside it; do not charge for it or fold it into something you
sell; do not bundle it with installers or advertising; and say whose work it is,
with a link to the official page where that is possible. Personal licence keys
stay personal and must not be shared, as before.

If you do mirror it, please say which version you host, or link to the official
page as well. FS-CUDA updates itself in place, so a copy left sitting on a
server will quietly fall behind.

*Also fixed:* the **Drizzle 2x** tick box could not be ticked. The Compact stack
buffer option added in 1.12.19 was placed in the same slot, so the two were drawn
on top of one another and Drizzle sat underneath, unreachable. Each has its own
row now. If you are on 1.12.19 and wanted Drizzle, this is the fix.

## 1.12.19

**A faster stacking option that costs nothing in quality, and FS-CUDA now says
so when it cannot find your graphics card.**

*Compact stack buffer.* While frames wait on the graphics card, FS-CUDA holds
each of their pixels as a 32-bit number. The step that throws out satellite
trails and cosmic rays reads that store far more than anything else in a run,
and it is limited by how fast the card can move it -- so storing each pixel in
half the space makes it faster. It also halves the memory a frame occupies,
which lets FS-CUDA work on taller strips of the image and re-read less overlap.

On 1089 frames the rejection step went from 53.4 to 48.3 seconds and the whole
second pass from 69.3 to 62.1, with the master unchanged: the same 684 stars,
the same noise, and the same stars measured 11.625 wide either way.

It was checked the same way on eight different stacks -- including a set shot
through a meridian flip, three narrowband filters, and half-hour exposures --
and nothing moved by more than 0.06%, with that difference going in both
directions from one set to the next. It is still off by default, because the
result is not identical to the last bit, and that is the standard everything
here has to meet before it becomes automatic. Turn it on under the options as
*Compact stack buffer*.

*No graphics card.* If FS-CUDA cannot find a CUDA graphics card it has always
carried on using the processor instead, which works and produces the same
master but takes many times longer on a large set. It did not say so anywhere,
so the only symptom was a stack that felt inexplicably slow. The options panel
now tells you plainly, and the tooltip names the three usual causes: a card
older than this version supports, a missing or very old NVIDIA driver, or a
laptop running on its built-in graphics.

## 1.12.18

**Some frames were being stacked at the wrong size and angle. They are placed
properly now, and the stack is faster for it.**

Registering a frame means finding the transform that lines its stars up with the
reference. On a 1089-frame session, 49 of those transforms came out impossible:
one frame was being resampled into the master at 7.19x magnification and turned
by 83 degrees, another at 9.74x, another shrunk to a tenth of its size. No
telescope does that between two frames of the same night.

Nothing caught them, and the two obvious checks cannot. The residual -- how far
the matched stars miss -- was 0.004, 0.001 and 0.000 pixels on the three worst
frames in the set, the best figures in the whole run, because a transform with
six unknowns fits three stars exactly no matter where those stars are. Counting
matched stars does not work either: two of the bad frames matched 27 and 24, all
of them clustered in one part of the sky, which says nothing about the far
corners.

What does work is geometry. Two frames of one session through one telescope see
the same sky at the same scale, so the transform between them can rotate and
shift but never magnify or skew. Frames that fail that test are re-fitted as a
plain shift, and left where they were shot if even that finds no support.
Rotation is deliberately not limited -- a mount that flips at the meridian turns
the field a full 180 degrees, and those frames are perfectly good.

For your masters this is mostly invisible: on the test session the noise and the
star sharpness did not move, because the outlier rejection was already throwing
away the pixels those frames misplaced. What it does mean is that a session where
this happens more often -- poor seeing, thin cloud, a mount that slipped -- is no
longer quietly stacking frames at the wrong scale.

It also made the stack faster. FS-CUDA sizes each upload from where a frame's
transform says its pixels come from, so an impossible transform demanded an
upload spanning the whole sensor. Sane transforms cut the data pushed to the card
from 31.6 GB to 22.1 GB and the integration pass from 71.6 to 67.3 seconds.

If any frame in your session needed re-fitting, the count is recorded with the
master.

## 1.12.17

**The option tooltips were still in English. They are translated now.**

In 1.12.16 the interface switched to French but the help text on the option
checkboxes -- Normalize, Autocrop, Defect fix, RGB align, Reject trails,
Drizzle, Per-pixel weight, Resume after interruption -- stayed English. Their
labels changed and their explanations did not.

Those tooltips reach the screen by a different route from the rest of the
window, and the pass that collected the text for translation never looked down
that route. Sixty-six more strings are translated as a result, including all
six of those tooltips.

What remains in English is deliberate and short enough to list: the sensor
pattern names RGGB, BGGR, GRBG and GBRG, which are the same in French; the
title bar, which Windows is told once before the saved language is read; and
the file-picker title, which belongs to a Windows dialog rather than to the
panel.

## 1.12.16

**The whole window in French, and three more file formats.**

There is now an **EN / FR** button beside the FS-CUDA wordmark at the top of the
panel. Pressing it switches the entire interface immediately -- no restart --
and the choice is remembered with your other settings.

Everything is translated: every label, button, heading, status line and dialog,
and all thirty-one tooltips including the long ones that carry measured tables.
Nothing is left half in English. The measured NUMBERS stay as they are: 5.57 px
is 5.57 px in both languages, and a decimal comma inside a table that already
uses commas would only make it harder to read. The manual has been bilingual
for a while and is unchanged.

**FS-CUDA now opens XISF and TIFF files, and no longer turns away FITS files it
should always have accepted.**

The reader used for every light demanded a very specific kind of FITS: 16-bit,
with one particular scaling. Frames from most other cameras and capture
programs were refused -- and refused in the middle of stacking, long after you
had chosen them. It now accepts any FITS whose pixel values are whole numbers
in the normal 0 to 65535 range, whatever the file says its type is. A camera
counts photons; how the program that saved it chose to write those counts is
not something you should have to think about.

**XISF** is the native format of a well-known processing suite, so it is what many people
already have. Calibrated frames, registered frames and masters can be stacked
directly, and the acquisition details in them -- exposure, filter, date -- are
read exactly as they are from a FITS file, so plate solving and the LRGB filter
split work as usual.

**TIFF** is what Siril, DeepSkyStacker and many capture programs export.
Greyscale or colour, 8, 16 or 32-bit. One thing to know: a TIFF carries no
exposure, filter or date, so a TIFF light cannot be plate solved from its
header and cannot be sorted by filter automatically.

Files that genuinely cannot be read now say so by name and tell you what to do
-- a compressed XISF, a BigTIFF, or a file whose values are not whole counts.
Nothing is quietly rounded to fit.

## 1.12.15

**A third off the analysis pass, and about thirteen seconds off a long run.**

Two changes that only pay together, which is why each of them measured as
useless on its own.

The stage that calibrates and debayers every frame was doing two jobs on one
thread: feeding the graphics card, and copying each finished frame out of the
transfer buffer. The copy is 104 MB a frame and was the larger half, so the
card sat idle waiting for it. The copy now happens on its own workers.

That alone changed nothing -- it simply moved the queue. With the copy out of
the way, reading and preparing the frames became the limit, and the largest
part of that was defect repair: a column or row defect belongs to the SENSOR,
so it sits in the same place all night, and looking for it in all 1089 frames
means finding the same nothing 1089 times. The first 16 frames are still
examined in full. If none of them has a defect the rate drops to one frame in
eight, and any frame that does turn one up puts it back to checking everything,
permanently. A camera that HAS defects is treated exactly as before.

Measured on a 1089-frame session:

    before   analysis 39.3 / 40.0 s     whole run 1m54 / 1m56
    after    analysis 25.1 / 26.8 s     whole run 1m40 / 1m42

Masters are byte-for-byte identical.

## 1.12.14

**One mono mode instead of two.**

Ticking **Mono / LRGB frames** used to reveal a second checkbox, *LRGB batch
(split by filter)*, which chose between stacking one filter and stacking a
whole session. That was a choice you should never have had to make: stacking a
single filter is simply the batch with one row filled — it writes that filter's
master and nothing else, exactly as the single-folder path did.

So the checkbox is gone. Mono goes straight to the filter rows, and the only
question left is the real one about your data: whether your frames sit in a
folder per filter, or in one folder with the filter named in the FITS header.

*If you had a mono layout saved with the batch switched OFF*, it used a
different set of Lights / Darks / Flats boxes and those paths do not carry over
into the per-filter rows. Pick that session's folders once and it will be
remembered as usual. A saved layout that already used the batch is unaffected.

**A memory bound on the frame readers.**

The threads that read frames from disk had no limit on how far ahead of the
rest of the pipeline they could run. On a long session they could hold every
frame in memory at once — on a 1089-frame run, tens of gigabytes. It had not
been reported, because the defect-repair stage happens to be slow enough to
hold those threads back, but a session with defect repair turned off was
running much closer to that edge than anyone intended, and was measurably
SLOWER for it.

They are now held to a bounded lead, which is under a gigabyte on that same
run. Masters are byte-for-byte identical; this is about not running out of
memory on a long night, not about speed.

## 1.12.13

**Your filters can now tell you when one of them is out of adjustment.**

Chasing the last of the coloured fringe on stars turned up something FS-CUDA
had never been able to say: on one M1 set the GREEN channel's stars were six
times more lopsided than red's or blue's — and so were its raw frames, before
any stacking. Green and blue were shot the same night and red on a different
one, yet green was the odd one out, which points at that filter's tilt or its
focus position rather than at the sky.

FWHM cannot see this. A lopsided star and a round one of the same width
measure identically, so nothing in any stacker would have mentioned it.

An LRGB or narrowband combine now reports how lopsided each channel's stars
are, and names the odd one out:

    combine: star asymmetry R +0.009  G -0.027  B -0.005
    combine: the G channel's stars are 3.2x more lopsided than the other two.
             That is not stacking - it is in the frames. Check that filter's
             tilt and its focus position.

It flags the one that disagrees with its neighbours, not simply a large value:
a bad night makes every channel lopsided together and there is nothing to fix
in that.

**A correction to the Consistency control's advice.** Its help claimed the
setting had never made a master softer. Measured on the three filters of that
same set, comparing the SAME stars in each master, it made two of the three
WORSE — and a plain upper limit on FWHM beat it on all three:

    filter   none    Consistency band   an absolute cap
    R       6.434    6.336              5.995
    G       5.927    6.026  (worse)     5.866
    B       6.938    7.111  (worse)     6.665

Neither control is right for every session. The band is symmetric, so on a
night whose sharpness drifts it removes one END of the session rather than the
odd frames, and a short session gives it little to work with. The claim has
been replaced by the counter-example, and once frames are analysed the panel
now also prices the alternative — what an absolute cap would keep — so both
are on the table with your own numbers beside them.

**Faster.** The calibrate and debayer stage spent 60% of its time filling
104 MB per frame with zeros that were overwritten a moment later. Removing
that took the analysis pass from 42.5 s to 38.8 s on a 1089-frame run, with
the master byte-for-byte identical.

## 1.12.12

**The coloured fringe on stars in an LRGB or narrowband batch. It was two
separate things, and 1.12.10 fixed neither of them.**

**The registration.** 1.12.10 rescaled the alignment tolerances for drizzled
masters, on the strength of a 1.14 pixel measurement. That measurement was
taken by cross-correlating whole images, which does not work on a filter set:
the channels are different EMISSION, so the nebula itself differs between them
and pulls the answer off the stars. Measured on the same masters, the whole
image said 0.44 and 0.76 px where the STARS were 0.17 and 0.18 px apart, and
disagreed about which direction. The registration was never a pixel out.

The real error changes SIGN across the field — one way at the centre, the
other at the corner — so no single shift could ever have removed it. That is
an affine transform failing to describe a genuine difference between two
finished masters, and a second-order one describes it. Measured on an M1
filter set, red against green over about 1500 stars:

    before   spread 0.136 px across the field, worst 0.28
    after    spread 0.016 px across the field, worst 0.05

Drizzled batches improve by the same factor. Run time is unchanged and every
channel came out slightly sharper.

**The halo.** What remained is not a registration error at all. Filters are
rarely shot in the same seeing, so their masters come out at different
sharpness — 5.57, 6.00 and 6.44 px on that set. A sharp core in one channel
sitting inside a broader halo in another IS a colour gradient across every
star, a green core in a magenta ring, and no amount of aligning touches it.

There is now a **Match channel sharpness** option (`--match-psf`) that blurs
every colour channel out to the widest. It removes that halo by construction,
and costs nothing measurable in time. It is OFF by default because it buys
that with colour resolution: green went from 5.57 to 6.43 px. That is usually
the right trade, since the eye takes detail from luminance and does not see
softness in colour, but it is a real loss and the choice is yours.

**The warning that should have told you.** FS-CUDA only mentioned mismatched
channels above a 30% spread, so a 16% spread — plainly visible as coloured
stars — passed in silence. It now speaks at 10%, quotes your actual numbers,
says the cause is the data rather than the software, and points at the switch.

Still there, and honest about it: part of the fringe comes from the channels
having differently LOPSIDED star profiles, not merely differently sized ones.
Matching the widths only reduces that part. It is being looked at.

## 1.12.11

**A master now records the settings that produced it, not just their names.**

Two masters stacked from the same 28 frames at different rejection sigma were
compared and turned out to carry identical history: both said
`rejection winsorized sigma` and neither said which sigma. The only way to tell
the runs apart was to compare the pixels themselves.

They did differ, just not where anyone would look. After matching the two
stretches the difference is 0.30% of the signal and sits entirely on stars —
1.7e-3 rms in the brightest 1% of the image against 1.5e-4 in the faint half,
with the background noise unchanged (4.271e-3 vs 4.260e-3).

That is rejection working correctly. Clipping only acts where the frames
disagree, which on well-registered calibrated subs means cosmic ray hits and
star cores where sub-pixel jitter spreads the samples. Everywhere else no
sample is an outlier at any setting, so both runs return the same plain
average. **On a couple of dozen clean frames, sigma is not a lever worth
turning** — it earns its keep on longer sessions, and on frames carrying
satellites, planes or real outliers.

So the files were not wrong. They were silent, and provenance exists precisely
so it is not. The history now records:

- the sigma low, sigma high and winsorization point actually used;
- GESD's alpha and outlier cap, or linear fit's sigmas;
- every frame-selection cut that is switched on, with its value.

`0 rejected` also now reads `0 frames dropped`. Read as a pixel count it
claimed rejection had done nothing at all, which is exactly the wrong
conclusion it invited.

## 1.12.10

**Two drizzle bugs in the LRGB / narrowband batch, both from the same cause:
nothing on that path knew a drizzled master's pixels are half-size.**

**Drizzled batches could not be plate solved.** The solver was told the master's
pixels were sensor pixels, which is only true when nothing rescales them —
drizzle halves them. It therefore searched at twice the real plate scale, and
against a 6% tolerance it can never match. Verified on a real drizzled M1
master: at the old scale the solve failed outright; at the correct one it solves
with **225 stars, RMS 0.36 arcsec**. Ordinary stacks were never affected, which
is why this only ever showed up on a batch.

**Stars had a coloured fringe on one side, with drizzle only.** The registration
that puts the narrowband onto the colour master's grid uses tolerances measured
in pixels, tuned for sensor pixels. On a 2× drizzled master those are half the
real tolerance, so the fit came out worse:

    no drizzle   0.26 px between colour and structure
    2x drizzle   1.14 px

All three colour channels come from the colour master, so they shift *together*
against the luminance — which is why the channels themselves measure perfectly
aligned everywhere, centre and corners, while the fringe is plainly visible. The
tolerances now follow the master's pixel size.

If you have a drizzled batch showing this, restacking will fix it — the frames
are fine.

## 1.12.9

**The Consistency control now runs the right way round.** It used to ask for a
sigma, and sigma runs backwards: 5 dropped nothing, 1.5 dropped the most. So the
scale read 0, 5, 4, 3, 2 — off at *both* ends and strongest in the middle. That
is not something anyone should have to learn.

It is now a plain strength from **0 to 10**:

    0     off - every frame kept (the default)
    1-3   gentle: trims only genuinely odd frames
    5     moderate
    8     the usual choice if you want the effect
    10    strictest: keeps only the most consistent frames

**Higher always means stricter.** On a 1089-frame session, strengths 1 to 10
drop 0, 2, 25, 73, 132, 188, 233, 255, 287 and 306 frames — each step does more
than the last, which the old scale never did.

Everything else about it is unchanged: stricter means sharper and shallower,
gentler means deeper and softer, and the line underneath still tells you exactly
how many of *your* frames the current setting would keep. If you had a value
saved, it is converted automatically — an old 2.0 becomes strength 9.

## 1.12.8

**Fixes the Consistency band tooltip, which did not appear.** The explanation
added in 1.12.7 was attached to the wrong thing: a small "off" label sitting
beside the box, which is empty whenever the band is switched on — so there was
nothing there to hover over. Hovering the box itself now shows the instructions,
as it was meant to.

## 1.12.7

**The Consistency band now tells you what it will do, and warns you when it is
the wrong tool.**

**It has limits.** The value is held between **1.5 and 5.0**, or 0 for off.
Outside that it genuinely cannot do anything, which was not obvious before: on a
1089-frame session, 0.5 and 1.0 both kept exactly the same 779 frames, and
anything from 5.0 upward kept all 1089. It used to accept any number and look
effective while doing nothing.

**Clear instructions**, in the tooltip:

    0    off - every frame kept (the default)
    1.5  the lowest setting that does anything
    2.0  the usual choice - start here
    3.0  gentler: drops fewer frames, keeps more depth
    5.0  the highest setting that does anything

Lower means sharper and shallower, higher means deeper and softer. There is no
best value, because it is a trade — so the software does not pretend to pick one
for you.

**It now shows what your setting would actually keep**, from the frames it has
already measured: *band 2.0 keeps 813 of 1089 (FWHM 6.07 to 7.97 px)*. No more
guessing and re-running.

**And it warns you when a band is the wrong tool entirely.** The band cuts evenly
either side of the middle, which only makes sense if your session has a middle.
If sharpness drifted steadily through the night, it removes one END of the
session instead of the worst frames — and that end might be the good one. FS-CUDA
now measures this and says so:

> This session DRIFTS (−0.91): the stars got steadily sharper through it. A
> consistency band cuts evenly either side of the middle, so here it removes one
> END of the night rather than the worst frames. Stacking the first and last
> thirds separately and comparing them will tell you more than any band setting.

On four real sessions the reading was −0.909, −0.003, +0.014 and +0.186, so the
warning appears on the one that drifts and stays quiet on the rest.

This is worth taking seriously. On the drifting session, the frames that measured
*sharpest* individually produced the *worst* master: stacking the first 400
frames gave 11.30 on matched stars against 12.75 for all 1089 — a bigger
improvement than any band setting offers.

## 1.12.6

**Your master now records how it was made.** Open any master in a FITS header
viewer and it says so outright:

    HISTORY FS-CUDA: stacked 1089 frames, 0 rejected
    HISTORY FS-CUDA: master dark APPLIED, master flat APPLIED
    HISTORY FS-CUDA: rejection winsorized sigma, debayer RCD, weighting noise
    HISTORY FS-CUDA: options: cosmetic defect normalize rgb-align per-pixel

This came from a simple question — "I can't see *building master flat*, only
*building master dark*" — that turned out to have no way of being answered. The
flat was being applied; there was just nothing that ever said so. A master is
the thing you keep, so it should tell you what went into it.

**Calibration no longer scrolls past.** Each master announces itself while it is
built, but a master takes only a few seconds to make, so the second message went
by right behind the first. There is now a line that **stays** until stacking
starts: `Calibration: dark from 41 frames | flat from 41 frames`.

**Two silent failures fixed.** A calibration folder containing no FITS files
returned quietly and the master was simply not applied, while the box still
showed a path — it now warns that it is stacking without one. And a single
master FITS file loaded with no message at all, so "loaded instantly" and
"ignored" looked identical.

## 1.12.5

**Large stacks on the classic engine now integrate on the graphics card.** That
path refused the card past 256 frames, because the processor measured faster
there. It did when that was written; it stopped being true when the integration
kernel was rebuilt in 1.12.3. Re-measured on 300 real frames:

| rejection | processor | graphics card | |
|---|---|---|---|
| Winsorized sigma | 87 s | 77 s | 1.1× |
| GESD | 297 s | 187 s | 1.6× |
| Linear fit | 222 s | **73 s** | **3.0×** |

Masters are identical to the last bit either way, so this is purely a speed
switch. `--no-gpu-large` restores the old behaviour on hardware where it does
not hold.

**Most people will never reach this.** The fast engine handles every stack of 16
frames or more, so the classic path only runs for lights that are not 16-bit, or
when you force it. It was worth correcting rather than leaving a stale
measurement in place, but it will not change an ordinary run.

Nothing else changes: this release is otherwise measurements and notes recorded
in the code, including four separate attempts to improve registration that were
each tested and rejected.

## 1.12.4

**A frame is now measured once, not twice.** Frame Selection measures every
frame before you review it — and stacking then measured every frame all over
again, doing the identical work and throwing the first result away. Analysis now
writes its measurements into the same checkpoint the stack reads.

    review your frames, then review again    13.2 s -> 0 s
    stacking after a review                  no longer re-measures anything

Being precise about the second line: the stack does not finish sooner. That pass
is limited by how fast frames come off the disk, so removing its calculation
frees the processor without shortening it. What you get back is the review loop —
adjusting a filter and looking again is now instant instead of a fresh pass over
every frame.

The cached numbers decide which frames get stacked, so the cache is strict about
when it may be used: change anything they depend on — calibration, debayer,
defect repair, the detection threshold — and it recomputes rather than serving a
stale answer. Verified on 300 frames: a cache hit reproduces all six
measurements exactly.

**Checkpoints written by 1.12.0 or earlier are no longer resumed.** They carry
the reference frame chosen by the *old* rule — the one fixed in 1.12.1, which
could leave a plume beside a bright nebula. Resuming one would have quietly
restored that choice, so those checkpoints are discarded and the work is redone
instead. This only affects an interrupted run you were part-way through.

## 1.12.3

**Frame analysis is about twice as fast, and gives exactly the same answers.**
The pass that measures every frame before Frame Selection ran read, then
calibrate, then measure, strictly in turn — so the disk sat idle while the
graphics card worked, and both sat idle while the processor measured. It also
read each frame as 32-bit floating point, moving twice the bytes it needed to.

    300 frames, back to back:   22.0 s -> 10.9 s

The numbers it produces drive which frames get stacked, so "faster" is only
acceptable if it is also identical. Every per-frame value from the old and new
builds was compared: across 300 frames, all six measurements — FWHM,
eccentricity, PSF signal, background, noise, star count — match to the last
digit.

**New: a Consistency band, under Frame selection.** It keeps frames whose stars
are close to the session's *typical* width, dropping both the soft ones and the
unusually sharp ones. Dropping the sharp ones is not a mistake: averaging star
profiles of differing widths gives a result broader than any single frame, so an
unusually narrow frame widens the master much as a soft one does. A stack wants
consistency, not the sharpest subs.

Measured at 2.0 sigma, comparing the *same stars* in each master:

| set | kept | FWHM before → after | noise |
|---|---|---|---|
| 1089 frames, drifting seeing | 813 | 11.83 → **11.45** | +16% |
| 124 frames, red filter | 110 | 5.98 → **5.87** | −1% |
| 107 frames, red filter | 95 | 8.89 → **8.12** | +4% |
| 91 frames, steady seeing | 91 | 6.78 → 6.78 | 0% |

It never made a master softer, and on a steady night it drops nobody at all. But
it buys sharpness with **depth** — the noise rose where it discarded frames — so
it is **off by default**. Which of the two you want is your call, and the tooltip
carries these numbers so you can make it. This control already existed on the
command line; it had no way into the window until now.

**Your raw frames are never modified.** That was always true, and it is now
checked automatically on every build: the test hashes every light before and
after a stack with all options on — including the two that rewrite image data in
memory — and requires them back byte-for-byte identical, same size, same
timestamps. A master can be rebuilt; a night of raw frames cannot.

## 1.12.2

**RGB align was making colour alignment worse, not better. Fixed.**

The option is meant to remove the colour fringing that atmospheric dispersion
leaves on stars, by shifting red and blue back onto green. It measured that
shift by comparing star positions between the three colour channels — and that
measurement does not work. On a master whose channels already sat within
**0.015 pixels** of each other it reported half a pixel for red and nearly a
pixel for blue, then dutifully applied them:

    channels before RGB align   0.015 px apart
    after, old version           1.31 px apart
    after, fixed version         0.013 px apart

The giveaway is that its two answers were near-opposite and diagonal — that is
the geometry of the colour filter array, so what it was measuring was a quirk
of centroiding an interpolated channel, not anything in the sky.

It now measures the shift by correlating the channels directly, and **declines
any correction below 0.4 pixels**, because resampling costs a little sharpness
every time and a correction smaller than the measurement is worth is not worth
making. On a well-tracked target high in the sky the normal result is that it
does nothing at all — which is the right answer, since the debayer already puts
all three colours on one grid. It still corrects a real shift: that case is
tested, and so, now, is the case of leaving an already-aligned master alone.

If you have masters stacked with RGB align on, they carry a roughly 1-pixel
blue-green split. Restacking fixes it.

## 1.12.1

**A stack could grow a faint plume beside a bright nebula. Fixed.** Reported on
a 1089-frame M57 set: a soft white flare running from the nebula toward the
bottom right of the master. It was not the telescope and it was not in the
frames — FS-CUDA was choosing a bad reference frame.

Every frame is registered against one **reference** frame, so that choice
decides how well the whole stack lines up. FS-CUDA picked the *sharpest*
frame. That sounds right and is not: on a night whose transparency drifts, the
frames that *measure* sharpest come from the worst end of the session. On the
reported set the typical frame measured 7.02 and it chose one measuring 4.90 —
30% sharper than the entire night, and the second-to-last frame taken.

    that reference    651 stars   noise 1.71   plume
    a typical one    1719 stars   noise 1.64   clean

The reference is now the most **typical** frame rather than the sharpest, and a
frame far sharper than the rest of the session is no longer eligible at all.

Worth knowing *why* it looked like a flare, because it explains why nothing
caught it sooner: registering against a poor reference leaves many frames
slightly misaligned. Outlier rejection removes a misplaced **star** — a small
bright dot in the wrong place stands out — but it cannot remove misplaced
**nebulosity**, because a slightly shifted copy of a soft glow blends into the
noise. So the stars stayed sharp while the nebula smeared. Every star-based
quality measure said the broken master was the *better* one.

If you have a master with this artifact, restacking is enough — the frames are
fine.

## 1.12.0

Stable release. Faster, and three things that were quietly wrong are fixed.

**The default settings now match the ones this program documents.** The Options
panel has always described a "Default setup" and the Restore button has always
applied it — but a new installation did not start there. Normalize, RGB align,
Per-pixel weight, Plate solve and Resume were all documented as on, Restore
switched them on, and a fresh install had all five **off**. Frame selection
started on Manual instead of Auto. The list existed in two places and only one
was kept up to date; there is now one copy, which Restore and the first run both
read, so they cannot come apart again. If you have used FS-CUDA before, your
saved settings are untouched — this only changes what a new installation starts
with.

### Speed


**Stacking is about 25 seconds faster on a 1089-frame set, and every master is
identical to the last bit.** The change is entirely inside the integration
stage — the part that decides, for each pixel, which frames to keep and averages
the survivors. Measured on the same 1089 real frames as the benchmark table:

| Settings | Before | Now |
|---|---|---|
| Normalize + Autocrop + RGB align + Per-pixel weight + Defect fix | 3 min 08 s | **2 min 43 s** |
| Same, plus Reject trails | 3 min 02 s | **2 min 35 s** |

The integration stage itself went from 71.8 s to 46.4 s — 35% off. Two things
did it, and both were found by measuring rather than reading the code:

- The rejection loop kept a *byte* per frame per pixel to record which frames
  had survived. It now keeps a **bit**. That is a fifth of everything the
  graphics card was reading, spent carrying one bit of information, and the card
  was running at 75% of the fastest it can possibly read memory — so the only
  thing that helps is reading less. It also frees 367 MB of graphics memory,
  which the stacker immediately spends on processing the image in taller strips.
- A counting table inside the median search had quietly landed in slow memory
  instead of registers. Moving it is invisible from the source; it took reading
  the compiler's own report on the kernel.

Everything above was verified against the previous build on real data, in all
three rejection modes (Winsorized Sigma, GESD, Linear fit) and on both engines.
Not "looks the same" — the files compare equal, byte for byte.

**New: `--fwhm-band`, a frame-selection filter on *consistency*.** It keeps
frames whose stars are close to the session's typical width and drops both the
soft ones and the unusually sharp ones. That second half sounds wrong and is
not: averaging star profiles of differing widths gives a result broader than any
single frame, so an unusually narrow frame hurts a stack much as a soft one
does. Measured on 1089 frames, comparing the *same physical stars* in each
master: `--fwhm-band 2.0` kept 814 frames and improved the master by 0.42 px.
It is off by default — it buys sharpness with depth, and which you want is your
call.

### Plate solving

**The file header was overriding the focal length you typed.** Every time a
stack finished, the Focal and Pixel boxes were silently overwritten with
whatever the FITS header said. That was meant to stop a stale value being used,
but it made the header the authority — and headers are wrong: the lights this
was found on record `FOCALLEN = 260` for a 2800 mm scope, because the capture
software wrote the wrong number. Anyone who typed the correct value had it
replaced behind their back, and the solve then could not work at any rotation.

The header now only fills a box you have left **empty**. When it disagrees with
what is set, the panel says so, shows what the header claimed, and offers a
button to use it — the choice is yours.

**A failed solve now tells you what your optics imply**, instead of just "check
Focal and Pixel size": *"Focal 260 mm with 3.76 µm pixels means 2.98 arcsec per
pixel, so this master would cover 2.49 × 2.49 degrees."* If that is not the
field you photographed, you know immediately which number is wrong.

**Solving was verified at every output scale** — full resolution, 2×2 binned,
2× drizzled and SuperPixel — by checking the sky coordinates written into each
master against the geometry it actually has. All four agree to better than half
a percent and land on the same point in the sky.

### Corrections

**Several notes in Options quoted measurements that had gone stale**, and
because they are prose nothing caught them. All re-measured on the same
300-frame set:

- SuperPixel was described three times as costing you the fast engine. It has
  not since 1.11.15 — it is the *quicker* of the two debayers (20 s against 23).
  Compared fairly, at the same output size and over the same 209 stars, it is
  also as sharp, finds more stars and is quieter. RCD stays the default because
  it keeps the full sensor resolution and you can always bin afterwards, which
  is a real reason, unlike the one that was printed.
- GESD was said to cost "about twice the time". On 300 frames it costs **six
  times** (23 s → 139 s) and got nothing for it here. Its cost grows with the
  size of the stack, which the old note did not say.
- Linear fit was said to cost "about a quarter more". It costs **twice**, and on
  a session with no drift it is far worse than the note implied: 329 stars at
  noise 7.36, against 774 and 3.18.
- Drizzle's cost was quoted as 1.5× and is 2.6×; trail rejection's as a third
  more, and it is free when Normalize is on.

### Housekeeping

**Scratch files left by an interrupted run are cleaned up straight away.** A
stack that is killed part-way through can leave tens of gigabytes behind — an
interrupted 1089-frame run leaves 11 GB. Cleanup used to wait six hours before
touching anything, and only ever looked for the older engine's files, so a
crash on the fast engine could leave its scratch until some later run happened
to sweep it. The owning process is now identified, and if it is gone the file
goes immediately. A completed stack has always cleaned up after itself.

## 1.11.16

**Defect fix is now nearly free.** It was the largest single cost in a default
stack; it is now barely measurable.

- Measured on 1089 frames: a run with Defect fix went from **3 min 32 s to
  3 min 08 s**. Switching it off now measures 3 min 09 s — in other words it is
  no longer possible to tell whether it is on from the clock. On a 107-frame set
  the whole run went from 20.7 s to 16.9 s. The masters are **identical to the
  last bit** — this is the same repair, done in parallel.
- The repair examines every row and column of every frame, and it was doing that
  on four threads while the rest of your processor waited on other work. It now
  spreads across the machine.
- The note in Options told you it cost about 13% and that you could take 26
  seconds back by unticking it. That is no longer true and has been corrected —
  there is now nothing to take back.

**Two new frame-selection controls, both off by default.** `--min-inlier-frac`
drops frames that matched too few stars during registration, and `--min-fwhm`
sets a *lower* bound on frame sharpness — which is not a mistake: a stack wants
frames of a **consistent** width, and unusually narrow frames broaden the master
just as unusually soft ones do. Both are measured but neither is yet proven to
improve a master, so neither is on by default and no quality claim is made.

## 1.11.15

**Every option now runs on the fast engine.** SuperPixel was the last one that
did not.

- **SuperPixel** is about **twice as quick**: measured on a 107-frame set,
  28.9 s → 15.6 s, and the master is **identical to the last bit**. It is the
  only debayer that halves the image as it works, which is why it took longest
  to move across.
- The **Slower engine (v1)** note in Options is now gone for good. Nothing you
  can tick brings it back. The classic engine remains only for machines with no
  CUDA graphics card, for lights that are not 16-bit, and for stacks too small
  to be worth the setup — none of which are choices you make in the window.

**`--no-defect` added to the command line.** Defect repair became on-by-default
in 1.11.10 and there was no way to switch it off from `fs_stack` — `--defect`
had quietly become a no-op. It changes your data, so there has to be a way to
say no. The GUI checkbox was always there.

## 1.11.14

**GESD rejection was measuring against the wrong number of frames near the edges
of a dithered stack.** Fixed. This changes GESD masters slightly; nothing else
is affected.

- Where your frames drift or dither, the edge of the stacked field is covered by
  only some of them. GESD averaged the frames that *were* there but divided by
  how many frames you gave it, so its idea of the sky level in that band came
  out too low — and lopsidedly so: it then always looked at the brightest
  samples first, could never remove a sample that was too *dark*, and needed
  outliers to be larger than they should have been before it acted. Precisely
  the moderate outliers GESD exists to catch, in precisely the region where the
  fewest frames are averaging them away.
- Measured on three real sessions, comparing before and after:

  | | noise | stars |
  |---|---|---|
  | 107-frame colour set | 5.11 → **5.09** | 1770 → **1797** |
  | 124-frame red set | 21.9 → **21.8** | 13605 → **13789** |
  | 91-frame narrowband set | 52.3 → 52.5 | 216 → 215 |

  Better on two, and level on the third. A correction is not the same thing as
  an improvement everywhere, and it would be dishonest to present it as one.
- **Winsorized sigma and Linear fit are untouched** — verified identical to the
  last bit. If you have never used GESD, nothing about your masters changes.
- If you have GESD masters you want to keep comparable, restack them or keep the
  old files; the difference is confined to the partly-covered border.

## 1.11.13

**GESD and Linear fit rejection now run on the fast engine too.** Between this
release and the last two, every option that used to push a stack onto the slower
engine has moved off it except one.

- Measured on a 107-frame set, and the master is **identical to the last bit**:

  | | before | after |
  |---|---|---|
  | GESD | 62 s | **45 s** |
  | Linear fit | 40 s | **26 s** |

- Drizzle with rejection switched off — the plain, ungated kind — moved across
  as well, so **every** drizzle mode is now on the fast engine.
- **SuperPixel is the only remaining option that asks for the slower engine.**
  The note in Options says so and nothing else.
- The Rejection descriptions no longer warn that GESD and Linear fit cost you
  the fast engine, because they no longer do. They now say what each actually
  costs in time.

Nothing about any image changes — this is speed only, in every case.

## 1.11.12

**Drizzle now runs on the fast engine — roughly twice as quick.** It was the
last big option that pushed a stack onto the slower one.

- Measured on a 107-frame set, and the master is **identical to the last bit**
  in every case:

  | | before | after |
  |---|---|---|
  | Drizzle 2x + Bayer | 56 s | **31 s** |
  | Drizzle 2x + Bayer + Normalize | 67 s | **48 s** |
  | Drizzle 2x on its own | 73 s | **45 s** |

- Nothing about the picture changes — same rejection, same trail masks, same
  normalization applied to every drop. Only the time.
- The **Slower engine (v1)** note in Options no longer lists Drizzle 2x,
  because it no longer applies.

**Two option descriptions were wrong and are corrected.** *Reject trails* said
it costs the fast engine; it stopped doing so in 1.11.0, and measured on 107
frames it now costs about a third more time (20.5 s → 27.2 s) with the fast
engine throughout. *Drizzle 2x* said it costs the fast engine and about 3× the
time; it is now about 1.5×.

## 1.11.11

**GESD and Linear fit rejection now run on the graphics card.** Choosing either
used to cost you far more time than it should have.

- Rejection is the step that decides, pixel by pixel, which frames disagree with
  the rest — that is what removes cosmic rays, satellites and aircraft.
  Winsorized sigma, the default, has run on the card for a long time. GESD and
  Linear fit never did, so picking either quietly moved the heaviest part of the
  stack back onto the processor. Measured on a 107-frame set, that one step took
  29 seconds against 2.6 seconds for the default.
- Both now run on the card. On those same 107 frames a **GESD** stack went from
  58 seconds to 39, and a **Linear fit** stack from 59 seconds to 32.
- The master is **identical to the last bit**. This is a speed change only;
  nothing about what comes out has moved.

Both options still ask for the slower engine overall, so the note in Options is
unchanged and still correct. That part is next.

## 1.11.10

**Defect fix could damage frames instead of repairing them.** Fixed, and it is
now on by default.

- The test that decides a column or row is bad compares it against how much the
  *other* lines vary. On a frame where they barely vary at all — a flat, a short
  or very smooth sub — that comparison lets ordinary lines look like defects, and
  it would replace a large part of the frame with averages of its neighbours. On
  such a set it could damage the subs badly enough that they failed to register.
  It now refuses outright whenever it would touch more than a twentieth of the
  lines: a camera has a few bad columns, not hundreds, so anything claiming
  otherwise is wrong and doing nothing is the right answer.
- With that fixed, **Defect fix is on by default**. It only acts on a line that
  stands far out from its neighbours, so on a healthy sensor it changes nothing
  at all — measured on a 107-frame set, not one pixel of 49 million moved — and
  since 1.11.9 it no longer slows the stack down either. If your camera does have
  a bad column, it is now repaired without you having to know to ask.

If you had deliberately switched Defect fix off, use **Restore** in Options or
untick it again; your saved settings are respected.

## 1.11.9

**Faster, with identical results.** Every change below was checked by comparing
the finished master byte for byte against the previous version's. Nothing about
your images changes.

- **Defect fix no longer switches you to the slow engine.** It was the last
  option doing that for a fixable reason. On a 107-frame set the same stack went
  from 35.8s to 20.7s. If you use it, it now costs roughly nothing.
- **Bayer drizzle is faster**: the heaviest stage of it now runs on the graphics
  card. Same 107-frame set, 49.3s to 44.4s.
- **Reject trails is faster too**, and noticeably so on the detection stage.

**One real fix in Reject trails.** When a frame contained many trail-like
candidates — bright gradients, dust, an aggressive edge — a genuine satellite
could be crowded out of the shortlist the detector examines, and silently missed.
The shortlist is now three times longer. On every frame with a confirmed trail
across four targets the same pixels are still masked, so if the detector was
already catching your trails you will see no difference; the change is there for
the frames where it was about to stop.

## 1.11.8

**Reject trails was flagging frames that carry no trail.** On a 1089-frame set it
called out 16 frames; only 3 of them had anything on them. Fixed.

- The test that decides "this line of pixels is a trail, not a coincidence"
  measures how *solidly* the line is filled in. A satellite is a continuous
  streak, so it fills its own path densely; a chance alignment of unrelated
  pixels does not. The threshold for that test was set some time ago and a later
  improvement to the measurement made it too lenient — real trails now measure
  three times higher than the bar, and the false ones were creeping over it by
  hundredths.
- Retuned to sit midway between the two, using the figure the detector was
  designed around. Every frame with a confirmed trail across four different
  targets is still caught, with exactly the same pixels masked as before.

If a frame was wrongly flagged, you were losing a patch of real sky on it for no
reason. That stops. Frames with genuine trails are unaffected.

## 1.11.7

**The manual described trail rejection as it worked two releases ago.** Corrected,
in both languages.

- The pipeline list put trail rejection *after* integration. It runs *before* —
  which is the whole reason a masked pixel can be supplied by your other frames
  rather than leaving a hole.
- The stage list under the progress bar had the same inversion, and named stages
  the fast engine does not show. It reports fewer because it does several at
  once.
- "Three things keep it from removing what you want to keep" is now four. The
  fourth is new in 1.11.6: dithering is no longer mistaken for a trail. If you
  noticed frames being flagged before and not now, that is why.

No change to stacking. If you read the manual through the **Manual** button, this
is the release that updates it.

## 1.11.6

**If you stack monochrome or narrowband frames with Reject trails on, it failed
outright. Fixed.**

Ticking both "Mono / LRGB frames" and "Reject trails" ended the run with

    error: debayer: called with DebayerMethod::None (mono)

on any set of 16 frames or more — which is every real filter set. It has been
broken since 1.11.0, when trail rejection moved onto the fast engine. Colour
frames were never affected. If you hit this, nothing was wrong with your data.

**Trail rejection no longer flags a frame for having moved.**

Your subs are dithered, so each one stops covering the reference somewhere, and
that edge is a perfectly straight line running the full width of the sensor —
which is exactly what a satellite looks like to the detector. Frames were being
flagged for their own registration border, with tens of thousands of pixels
masked along it.

Measured on 1089 real frames: **20 frames and 213,106 pixels masked becomes 16
and 113,092**. On a 200-frame subset, both flagged frames were the border and
neither is flagged now. The pixels involved sit at the very edge of the field,
where coverage is lowest and Autocrop usually trims them anyway, so masters
barely move — but the count of frames "carrying a trail" was largely counting
dither, and is now honest.

## 1.11.5

**Runs with both Normalize and Reject trails on are noticeably quicker.**

With those two together the program was preparing every frame twice — reading it
onto the graphics card, calibrating and debayering it once for the trail
detector and again for the background matching. It now prepares each frame once
and both use the result.

    1089 frames, full quality set:   3 min 39 s  ->  3 min 02 s

Combined with 1.11.4, the same stack has gone from 3 min 55 s to 3 min 02 s.

Your masters are byte-for-byte identical, verified on 1089 real frames. If you
use Normalize without Reject trails, nothing changes for you — there is only one
preparation pass in that case and it was already doing the minimum.

## 1.11.4

**Most stacks are now noticeably faster, and nothing about the results changes.**

- **Stacks between 16 and about 130 frames were using the slower engine.** They
  no longer do. FS-CUDA picks between two engines by frame count, and the
  threshold was set back when the fast one genuinely lost on small stacks. It
  has not lost for a long time — it has since taken on monochrome, normalization,
  autocrop, resume, per-pixel weighting and trail rejection, and got quicker at
  all of them — but the threshold was never revisited.

  Re-measured on real frames, both engines, identical masters throughout:

  | frames | before | now |
  |---|---|---|
  | 32 | 7.9 s | **4.9 s** |
  | 64 | 10.0 s | **9.0 s** |
  | 128 | 25.5 s | **16.8 s** |
  | 200 | 41.2 s | **26.1 s** |

  Below 16 frames the old engine really is quicker, and still gets the work.

- **Large stacks are a little faster too**, from removing redundant work in the
  trail pre-pass: 1089 frames with the full quality set went 3 min 55 s to
  3 min 39 s.

- A fix worth naming even though you would never have seen it: when two
  candidate trails tied on exactly equal evidence, which one got masked depended
  on an ordering the code never guaranteed. Same frames in, same measurements,
  potentially different pixels out. It is now decided explicitly.

Your masters are unchanged — byte for byte, on 1089 real frames, on every path.

## 1.11.3

**Large stacks on the CPU path could die without saying anything. Fixed.**

On a big run — 1089 frames with Normalize, Autocrop, RGB align and Per-pixel
weight — the program could vanish partway through registering, with no error
message and nothing saved. It needed a machine with plenty of free memory to
show up, which is why it survived this long.

Three separate faults, all now fixed:

- **It was claiming too much memory.** The working budget was set from the free
  memory reported at startup, as though the whole of it were available to the
  program. It is not: while stacking, Windows is also caching the frames being
  read and the working file being written. On a 64 GB machine that meant asking
  for about 52 GB and eventually being refused one allocation too many. It now
  leaves the cache room to work — and the run is *faster* that way, not slower:
  6 min 38 s against 7 min 35 s when forced smaller by hand.

- **When memory did run short, it gave up instead of using the disk.** Frames
  are held in RAM up to a limit and spilled to a working file beyond it. If the
  RAM side failed, the run ended — with the working file sitting there unused.
  It now simply stops growing and spills from that point on.

- **The error was being destroyed on its way out.** A background thread was
  being torn down as the failure propagated, which on Windows ends the process
  immediately and discards the message. That is why there was nothing to report.
  Any failure now reaches you as an error instead of a disappearance.

If you have hit an unexplained exit on a large stack, this was very likely it.
Nothing about image results changes.

## 1.11.2

**The "Slower engine (v1)" warning was still blaming Reject trails.**

If you ticked Reject trails, the options panel told you the run had dropped onto
the slower engine. It had not — 1.11.0 moved trail rejection onto the fast one
and the warning was never updated. So for two releases the program argued
against an option that now costs about 30 seconds on a 1089-frame stack instead
of roughly doubling it.

Nothing about stacking changes. If you turned Reject trails off because of that
message, you can turn it back on.

The warning and the engine now read from the same place, so it cannot say one
thing while the program does another. That had happened twice: SuperPixel was
missing from the list entirely, and then trail rejection stayed on it after
moving. A test now checks the claim against the real engine rather than against
a second copy of the rule.

## 1.11.1

Two options that were removed from the window some releases ago were still
described in the manual as though you could pick them, and were still reachable
from the command line. Both are now gone entirely, along with every mention of
them.

- **The second debayer method** — retired in 1.5.13 because RCD beat it on every
  measure, but the manual still listed it beside RCD and SuperPixel.
- **The sharper resampling option** — retired for the same reason. Measured on
  900 real frames it sharpened nothing (FWHM 9.34 against the default's 9.31)
  while costing stars and adding noise.

Your masters are unchanged: both were off by default and the code that remains
produces bit-identical output — every engine-parity check still reads exactly
zero. Existing settings files still load.

## 1.11.0

**Trail rejection is about twice as fast, and produces exactly the same master.**

Nothing about the trails themselves has changed — the same frames are flagged,
the same pixels masked, and the resulting file is byte-for-byte identical to the
one 1.10.0 produced. This release is purely about what ticking the box cost you.

- **"Reject trails" no longer drops the whole run onto the slower engine.**
  FS-CUDA has two stacking engines, and the fast one could not do trail
  rejection, so switching the option on quietly switched engines too. Measured
  on 300 real frames: **75.7 s → 35.3 s**. With local normalization as well,
  **93.7 s → 50.3 s**.

  The fast engine never builds a whole registered frame in memory — that is why
  it is fast, and why it could not run a detector that needs one. It now warps
  each frame through the same GPU path it already uses for stacking, hands that
  to the unchanged detector, and keeps only the list of pixels to mask.

- **Local normalization + trail rejection now works on the fast engine too.**
  This combination was the last one still forced onto the slow path.

- Three further speedups inside the new detection pass, worth 20.9 s → 9.2 s of
  it on those 300 frames: recycled frame buffers instead of allocating and
  clearing 32 GB of memory that was immediately overwritten, page-locked
  transfers, and copying back only the brightness the detector actually reads
  rather than all three colour channels.

If you do not use trail rejection, this release changes nothing for you.

## 1.10.0

Trail rejection was rebuilt. On the test data it went from finding **none** of
the satellite trails you could see in the frames to finding **all three**, while
throwing away far less of your night.

- **Trails now remove PIXELS, not whole frames.** A trail is about 0.1% of a
  frame; the old behaviour discarded the other 99.9% with it. Measured on 38
  real subs: **18,608 pixels masked instead of three whole frames — 2,642× less
  data lost**, the same trails gone, and **11 stars recovered** in the master.
  Quality now equals not rejecting at all.

  The masked pixels are simply absent for that one frame, so the others supply
  them. Nothing is invented — this is not the old "patch it with the reference",
  which is what once carved a band through M57.

- **Faint trails are detectable at all now.** The line detector's angle grid was
  1.5°, and across a 4,650 px frame a half-cell error moves a line by 61 px — so
  a faint trail's evidence smeared across 30 cells and could never register.
  Worked through: 765 votes total, 25 in the best cell, against a threshold of
  82. It was mathematically impossible, which is why raising sensitivity had
  never helped. The grid is now four times finer for the same memory.

- **Diffraction spikes are no longer mistaken for trails.** Brightness cannot
  tell them apart — on real frames the spike from a bright star just outside the
  field was the *strongest* line in most subs, brighter than a genuine satellite
  elsewhere. A spike radiates *from a star*, so lines passing through one are
  now spared, at any angle.

- **The width test follows your seeing.** A trail is blurred by the same optics
  as the stars, so it can never be thinner than they are. A fixed 6-pixel limit
  sat below a 7.04 px FWHM and was rejecting real trails for being exactly as
  wide as they must be — one of them by a single pixel.

- **Same detector on every path.** Trail behaviour used to change depending on
  whether Drizzle was ticked: two unrelated options, one outcome. Fixed.

- **You can see what it did.** The result panel now reports how many frames
  carried a trail and how many pixels were masked. Nothing is dropped, so
  "Rejected 0" was previously all you saw.

- **New: Linear fit rejection.** Clips each pixel against a line fitted to its
  sorted samples rather than against the median. Reach for it when a session
  drifted in transparency or sky level, where sigma clipping's threshold widens
  and lets outliers hide. On a stack with no drift it is *worse* — measured 924
  stars and noise 29.0 against 938 and 27.3 — so it stays off by default and the
  tooltip says so.

## 1.9.1

- **The narrowband colour products are about twice as fast.** Asking for SHO,
  HaRGB and RGB_SHO together cost **8.1 s; it now costs 4.0 s** — measured on the
  same machine against the 1.9.0 build, not estimated.

  Each product used to register the narrowband masters itself, onto the same
  pixel grid as the others — eight registrations where three do, plus the same
  16 megapixel star detection repeated eight times. They are registered once now
  and shared.

  Three smaller ones with them: finding a channel's sky level no longer
  duplicates the whole 65 MB image to read one number out of it, the SHO channel
  balance takes two order statistics instead of sorting 3.2 million samples three
  times, and the colour smoothing now uses every core like the rest of the
  pipeline.

- Your files are unchanged in all but the last decimal. The single-filter masters
  are byte-identical; the colour products move by at most 0.3 ADU on an 840 ADU
  sky, from the sampled median — 2% of one step of the 16 ADU your camera
  quantises to.

- **New in the manual: how to tell whether to bin or to drizzle.** Work out your
  plate scale and pixels-per-FWHM, and the answer follows. Above ~4 px per FWHM
  you are oversampled and **Output binning 2×2 is a free doubling of
  signal-to-noise**; below ~2 you are undersampled and drizzle genuinely helps.
  Measured on a real 1325 mm / 3.8 µm rig at 5.7 px per FWHM, drizzling would
  have made the result *worse* — more pixels, no more detail, noise spread
  thinner. Both languages, with the arithmetic.

## 1.9.0

- **New: `<name>_RGB_SHO.fits`** — broadband **colour** with narrowband
  **structure**. The one to reach for when the SHO shows detail your RGB does
  not. A luminance is built from all six filters, weighted by how well each
  measured, and replaces the colour master's brightness; colour and star colour
  stay broadband.

  Measured on real M1 masters it comes out better than the plain colour master on
  every channel: sky noise 12.9 → 11.8 and nebula SNR 27.3 → 29.0 in red, with
  green and blue similar — and it carries the filament structure the broadband
  continuum was hiding.

  Expect a measured improvement, not a dramatic one. SHO looks striking because
  it discards the continuum entirely, which is also what makes it unnatural;
  RGB_SHO keeps the true rendition.

- Two things this needed, both found by measuring rather than assuming:

  Building the luminance from **narrowband alone wrecks the image**. Replacing a
  luminance replaces the brightness outright, so the Crab took the narrowband's
  amplitude — 60 ADU above sky against broadband's 360 — and nebula SNR fell from
  27 to 3.7. The structure survived and the contrast did not. All six filters
  together fix it.

  The **colour is smoothed** slightly before the swap while the luminance stays
  sharp. Scaling by a luminance injects its noise into all three channels, which
  showed as coloured speckle across the background; colour carries no fine detail
  the eye can resolve, the same reason image codecs subsample it.

- **The SHO channels are now balanced.** Sky backgrounds were already matched to
  a common zero point; each channel is now also linearly rescaled so its signal
  spans the same range as the others. Without it a SHO is dominated by whichever
  line is strongest — Ha carried 3.5× the signal of SII and OIII on real data,
  which is exactly why an unbalanced SHO comes out uniformly green.

  The rescale is `out = a × in + b` — strictly linear, so nothing is clipped or
  gamma-shifted and downstream work is unaffected. The gains are printed in the
  run log. This is the standard mechanical step, not a colour calibration.

- Command line: `--rgb-sho`, implying `--combine`.

## 1.8.0

- **New: a colour SHO master.** The Hubble palette — **SII → red, Ha → green,
  OIII → blue** — written as `<name>_SHO.fits`. Without SII it falls back to
  **HOO** (Ha → red, OIII → green and blue) and is named `_HOO`, so which mapping
  you got is never in doubt. Without OIII neither exists and nothing is written.

  Expect a strong green cast from raw SHO. That is correct: on a typical emission
  target Ha is several times stronger than the other two, so green dominates. The
  sky backgrounds are matched for you; balancing channel *gain* is a colour
  decision and stays yours — a linear fit then SCNR is the usual next step.

- **New: RGB deepened with narrowband,** `<name>_HaRGB.fits`. Ha is added to red
  and OIII to blue, green untouched, so you keep the real colour and the star
  colour only broadband can give while narrowband carries the nebula.

  The blend is a background-matched maximum, not a sum. A star appears in both
  filters and adding them inflates it (10000 + 3000); the maximum leaves it at
  whatever the better filter measured, and nebulosity — far brighter in
  narrowband — wins on its own with no ratio to invent.

- **All three colour outputs share one pixel grid.** The colour master, SHO and
  HaRGB overlay exactly as layers, and a single plate solution describes all
  three. The single-filter masters keep their own grids and carry no WCS, because
  each is stacked against its own reference.

- **A meridian flip between sessions is handled.** Narrowband shot on the other
  side of the meridian, 180° from your broadband, registers correctly — matching
  is on star patterns and rotation-invariant. Verified on real frames: rotating
  half a set by 180° reproduced the unrotated master exactly.

- A palette is a convention, not a measurement, so neither output is ever
  produced silently: each is named for exactly what it is, and the run reports
  the mapping it used.

- Command line: `--sho` and `--hargb`, both implying `--combine`.

## 1.7.0

- **An LRGB batch no longer writes anything until you press Save.** It used to
  write every master the moment each filter finished — up to seven files per run,
  before you had seen a single one of them. They are now held in memory and
  written only when you export.

  This matters beyond tidiness. FS-CUDA is donationware, and both the export
  watermark and the trial counter live in the Save handler. Files written by the
  batch went around both, so a batch produced unwatermarked, uncounted exports.

- **Red, green and blue are always combined into one colour master.** The
  *Combine to RGB* checkbox is gone: the combine needs all three and already
  tells you when they are missing, so there was never a decision to make.

- **Save writes one colour master, not a redundant pile.** You get `<name>.fits`
  — plate-solved when Plate solve is on — plus only the filters the colour master
  cannot contain: `_L`, `_Ha`, `_OIII`, `_SII`. Luminance is only the
  registration reference and narrowband never takes part, so those would
  otherwise be lost, and a narrowband-only night still exports everything.

  There is no `_R`, `_G` or `_B` file any more. That data is already inside the
  colour master; the old `_RGB.fits` was a byte-identical duplicate of what Save
  wrote next to it.

- **One press is one export.** However many files a Save writes, it counts once
  against the trial — an LRGB user was otherwise burning it several times faster
  than an OSC user for the same single night.

- Astrometry is attached to the colour master only. Each filter is stacked
  against its own reference, so the narrowband masters do not share the colour
  master's pixel grid; copying its solution onto them would put every star in the
  wrong place while looking perfectly valid.

- The command line is unchanged: `fs_stack --lrgb` has no Save button, so it
  still writes every master itself.

## 1.6.9

- **Fixed: "Darks Light" was clipped.** Same fault as "Lights OIII" in 1.6.8, in
  a second place the fix had missed — a hard-coded column position. Every label
  in the folder panel now measures itself.

- **Fixed: an LRGB batch with Frame selection *Off* ignored your settings.**
  Reject trails, Normalize, Autocrop, per-pixel weighting and the rejection and
  weighting modes were all silently dropped and the stack ran with defaults.
  Turning frame selection on happened to hide the bug. Only LRGB batches were
  affected.

- **Improved: trail rejection measures candidate trails correctly.** The
  detector locates candidates on a coarse 1.5° grid, then measured each one at
  that grid position. Across a 4650 px frame a half-cell angle error puts the
  line 61 px away from where it looks, so it was measuring blank sky: a real
  satellite track came out 4–5× too faint and 2–3× too wide, failing both tests
  it should have passed. Each candidate is now fitted to its own pixels first,
  and width is measured across the track instead of counting every noise wiggle
  in the frame.

  This changes what the detector *sees*, not yet what it *drops* — flagged sets
  are unchanged on 239 real frames across two targets. It is the groundwork for
  catching faint trails, which needs a further change.

  Note what trail rejection cannot do: it drops frames that disagree with the
  others, so it only removes a trail present in a *few* frames. A diffraction
  spike or reflection from a bright star lands in the same place in every frame
  and no amount of frame rejection will remove it — that one is fixed at the
  telescope, not in software.

## 1.6.8

- **New: a dark per narrowband filter.** The single **Darks** row is now **Darks
  Light**, serving L, R, G and B, and **Darks Ha**, **Darks OIII** and **Darks
  SII** sit beside it.

  This is not tidiness. A dark only cancels the sensor's own signal for the
  *same* exposure, and narrowband subs are routinely 300 s or 600 s where
  broadband is 120 s. Calibrating a 300 s Ha sub with a 120 s dark leaves most of
  the dark current behind. Leave a narrowband Darks row empty and that filter
  falls back to Darks Light, so nothing changes if you shoot everything at one
  exposure.

- **Fixed: "Lights OIII" was clipped to "Lights OII".** The label column was a
  fixed width from before narrowband existed. It is now measured from the widest
  label actually drawn, so it survives longer names, a font change or a different
  display scale.

## 1.6.7

- **New: Ha, OIII and SII stack in the LRGB batch.** Narrowband filters were
  skipped with a warning; they now have their own slots and produce `<name>_Ha`,
  `<name>_OIII` and `<name>_SII` alongside the broadband masters. The usual
  spellings are all recognised — `Ha`, `H-alpha`, `H_Alpha`, `OIII`, `O3`, `SII`,
  `S2` — in the FITS `FILTER` header or as their own folders.

- **Restored: Lights L and Flat L.** The per-filter layout now has a row for
  every filter: L, R, G, B, Ha, OIII, SII. Leave a row empty for a filter you did
  not shoot.

- **Narrowband stacks but does not become a colour image.** Combine to RGB still
  needs red, green and blue. SHO and HOO are conventions rather than facts, and
  there is no single correct mapping from three narrowband filters to three
  colour channels — choosing one inside FS-CUDA would bury a decision you could
  not see or change. You get the masters; the palette belongs to your processing
  software.

  A filter this version does not recognise is still reported rather than guessed,
  so an unlabelled wheel slot never lands in a channel by accident.

## 1.6.6

- **Fixed: Frame selection now works for LRGB batches.** The setting was visible
  and changeable during an LRGB run and did nothing at all — a control that
  ignores you is worse than one that is not there. Review now happens for a batch
  exactly as it does for a single stack: measure, choose, then stack.

  Every filter's frames appear in **one** review window, tagged `[R]`, `[G]`,
  `[B]`, so you judge the whole night at once instead of one dialog per filter.
  Your choices are handed back to each filter separately.

- **New: the kept count is broken down per filter.** This matters more than it
  sounds. The filters do not share a distribution — measured on a real session,
  frame FWHM ran 6.0–7.1 in red, 7.6–7.7 in green and 7.8–7.9 in blue. One
  threshold applies to all of them, so `FWHM < 7.5` keeps most of red, cuts most
  of green and removes **every blue frame**, while the overall "kept" number
  still looks healthy and Combine to RGB then has no blue channel to work with.

  The review now shows `R 190/201  G 195/202  B 4/194`, turns red when a filter
  falls below three frames, and says outright that blue is usually the softest
  and noisiest. Set thresholds loose enough for your worst filter, or judge from
  the histograms.

  With Frame selection **Off**, nothing changed and nothing extra is read.

## 1.6.5

- **New: a Manual button in the header.** The full user manual — every option
  explained, both languages — now opens inside FS-CUDA instead of living only on
  the web page. It is built into the program, so it works with no internet
  connection and always matches the version you are running. There is a search
  box, because it is a long document.

  The manual now also covers monochrome cameras, the LRGB batch and Combine to
  RGB, and explains what the plate solve checks before it will write coordinates.

## 1.6.4

- **Fixed: no more console window flashing during Save FITS.** The plate solve
  and the target search fetched their data through a command shell, which opened
  a black window on screen for the length of the call. They now run without one.

- **Fixed: the plate solve could write a wrong sky position and call it a
  success.** If the Focal or Pixel size was wrong, the search ran at the wrong
  plate scale and could still settle on a handful of stars — reporting an
  excellent RMS, because a fit with six stars has no room left to be wrong in.
  That solution went into the file and only surfaced later, in another program:
  a real case wrote a position at half the true scale from six stars, and
  a spectrophotometric colour calibration then reported "only 0 samples are available"
  because every catalogue star landed on empty sky.

  A solution now has to rest on at least 15 matched stars. Below that it is
  refused and **no coordinates are written at all** — a wrong position is worse
  than none, because everything downstream believes it. A solve that only just
  clears the bar is accepted but says so.

- **Fixed: Focal and Pixel size are filled in from the image.** They are in the
  FITS header your capture software already writes (`FOCALLEN`, `XPIXSZ`), so
  they are read from the finished master instead of being typed in and left
  stale. This is what caused the case above: 2800 mm still in the box for a
  1325 mm scope.

- **Improved: when a solve fails it now says "Please check Focal and Pixel
  size".** Wrong optics are by far the most common cause, and the old message
  named no suspect.

- **Faster: monochrome stacking again, about 1.3x on top of 1.6.3.** Frames are
  now calibrated in parallel rather than one at a time. A 201-frame filter went
  from 25.0 s to 19.7 s — twice as fast as before 1.6.3 — and the master is
  still byte-identical.

## 1.6.3

- **Monochrome stacking is now GPU-fused, and about 1.6x faster.** Mono used to
  fall back to the classic engine. It no longer does: the GPU band kernels carry
  a single channel and skip the demosaic entirely, which also lets each band be
  roughly three times taller for the same video memory.

  Measured on a real 597-frame LRGB session (4656 × 3520): **2 min 6 s → 1 min
  16 s** for three masters plus the combined RGB. A single 201-frame filter went
  from 39.7 s to 25.0 s.

  **The masters are byte-identical to the ones the old path produced.** This is
  a speed change and nothing else — same rejection, same weighting, same pixels,
  verified by comparing whole files, not just statistics.

  Colour stacking is untouched.

- **Corrected: the engine warning claimed the GPU was idle when it was not.**
  The Options panel said "CPU path" for six different settings, and the tooltip
  went further with "the GPU stays mostly idle". The classic engine still
  integrates on the GPU, and for colour data calibrates and debayers there too —
  what it gives up is keeping every stage in video memory. It now reads "Slower
  engine (v1)" and explains which stages run where. Mono has been removed from
  that list, because it is no longer one of them.

## 1.6.2

- **Simpler per-filter layout: R, G and B only.** The *A folder per filter*
  layout no longer shows Lights L and Flat L, so it is seven rows instead of
  nine. If you had set an L folder in 1.6.1 it is cleared, so it cannot keep
  feeding the run from a row you can no longer see.

  Luminance itself still works: *One folder, split by FITS FILTER header* finds
  an L filter on its own and applies it as luminance when combining.

## 1.6.1

- **New: choose how your filters are organised.** LRGB batch now offers both
  layouts, picked with a radio button:

  *A folder per filter* — give each filter its own lights folder and its own
  flat, with one shared Darks row. A filter you did not shoot: leave its row
  empty.

  *One folder, split by FITS FILTER header* — for a session captured straight
  into a single directory, where each frame's FILTER card decides its channel.
  This is what 1.6.0 did, and it stays the right choice when hand-sorting
  hundreds of frames is the alternative.

- **Fixed: a Flat given as a FOLDER failed the whole run.** The per-filter Flat
  rows are folder pickers and the setting was always documented as accepting a
  folder or a single master, but a folder was opened as if it were one file —
  so every filter died with "FITS: cannot open". A folder of raw flats is now
  integrated into a master, exactly as the single-stack path has always done.
  The same fix applies to Darks.

## 1.6.0

- **New: monochrome camera support.** Tick *Mono / LRGB frames* in Input and
  nothing is demosaiced — the master stays a single channel at full sensor
  resolution. Bayer drizzle and RGB align switch themselves off (they mean
  nothing without a colour filter array) and cosmetic repair uses the adjacent
  eight pixels instead of the same-colour neighbours two pixels away. Note that
  mono runs on the v1 engine: the fused band kernels demosaic in hardware and
  have no mono path, so expect v1 timings.

- **New: LRGB batch — every filter in one press.** Tick *LRGB batch* and Lights
  becomes ONE folder holding all your filters. Each frame's FITS `FILTER` card
  decides its channel, so nothing needs hand-sorting; the folder is searched
  recursively, so per-filter subfolders work just as well. Darks is shared
  (darks do not depend on the filter) and Flats is a folder of master flats,
  matched to each filter the same way. One press writes `<name>_L`, `_R`, `_G`,
  `_B`. Measured on a real 597-frame session: 2.1 minutes, all 597 frames used.

  Frames marked dark, flat or bias by `IMAGETYP` are skipped, so pointing
  Lights at the session root does not stack your calibration frames. Anything
  with no recognisable filter is **reported, never guessed** — treating Ha as
  red would produce an image that looked plausible and was wrong. Press *Scan
  filters* to see the split before committing to a long run.

  A filter that fails does not discard the others: losing three hours of R, G
  and B because L had one unreadable frame is the wrong behaviour.

- **New: Combine to RGB.** After stacking each filter, the masters are
  registered onto a common frame and written as one colour image `<name>_RGB`.
  L is applied as luminance when present, otherwise G is the reference (it has
  the most stars, which gives the weakest channel its best chance). Channel
  backgrounds are matched by **offset**, which removes the filter-to-filter
  pedestal without inventing a colour balance. Edges where the channels do not
  overlap are trimmed, and the per-channel FWHM is reported — if the channels
  differ in sharpness by more than 30% you are told, because combining
  unmatched star profiles puts coloured halos on bright stars.

  **The result is linear and registered but NOT colour-calibrated.** Making red
  mean red needs photometry against a star catalogue; do the colour calibration
  in your processing software.

- **Fixed: a light list written by a Windows editor lost its first frame.**
  Notepad, VS Code and PowerShell all write a byte-order mark at the head of a
  text file, and those three invisible bytes attached themselves to the first
  path — so one frame per filter could not be opened and the whole filter
  failed, reporting a corrupt file when the real problem was the text encoding.

- **Fixed: Autocrop and Combine to RGB could not be used together.** Autocrop
  trims each filter by its own dither, so the masters came out at slightly
  different sizes and the combine refused them. Registration never needed
  matching sizes — it matches star patterns, not pixels — so it now accepts
  them and trims to the overlap as it already did.

## 1.5.17

- **Fixed: Frame Selection left most frames unmeasured.** The analysis pass
  measured the first 8 frames, then skipped ahead and carried on from frame 64,
  so everything in between showed FWHM 0.000, Ecc 0.000 and 0 stars. Worse, a
  zero passes every "less than" filter, so those frames were silently KEPT by a
  rule like "FWHM < 7.5" and the counter reported far more frames kept than had
  actually been checked. On a 100-frame set, 56 frames were never measured.
  Stacking itself was never affected — it measures every frame through a
  different path — so your masters were fine; only the Frame Selection table
  and the choice it made were wrong.

## 1.5.16

- Frame Selection: the "PSF Sig Weight" filter label was cut off mid-word. The
  label column is now measured from the text rather than fixed, so it fits at
  any font size or display scaling.

## 1.5.15

- A shorter header. The name, version and licence line now sit in two compact
  rows beside the badge instead of four stacked ones, giving the controls
  column back about 28 pixels.

## 1.5.14

- **The default setup is written down.** The Options section names it, every
  tooltip says whether the default has that option on or off, and a Restore
  button puts everything back with one click. The default keeps the stack on the
  fused GPU engine, which is the fast path.

## 1.5.13

- **Every option now explains itself.** Hover any setting and you get what it
  does, what it costs, and when to use it — with the measured number wherever
  there is one. Each also says plainly whether it drops the stack off the fast
  GPU engine, which is the biggest speed lever in the program: 152 s against
  383 s on a 1089-frame run.
- The warning that names the options costing you the GPU engine was missing
  SuperPixel, so a stack running slowly because of the debayer blamed only the
  other settings.
- **Two options removed.** Both were choices that cannot win. RCD beats the
  older debayer on every count, and the sharper resampling option — offered as "sharper"
  — measured no sharpening at all (FWHM 9.34 against the default's 9.31) while
  costing stars (531 against 554) and noise (1.91 against 1.79). Existing
  settings files still load; a stored value for either resolves to the default.
- The autocrop coverage slider sat under Defect fix, two rows below the box it
  belongs to. It is now directly under Autocrop.
- **The preview stretch is fixed at its gentlest setting** and the Shadows and
  Midtones sliders are gone. Shadows set the black point below the sky, so a
  higher value clips less; at the maximum nothing real is driven to black, and
  the background lands in the same place either way because the midtones are
  solved to put it there. Compared both on a real 1089-frame master: same
  background, cleaner sky. Display only — it never changed your saved data.

## 1.5.12

- **Fixed: plate solving failed on SuperPixel masters** ("match failed"). The
  solver works out the expected image scale from your focal length and pixel
  size, then searches within a few percent of it — but it only knew that drizzle
  changes the master's pixel size, not that SuperPixel doubles it. So it hunted
  at half the true scale and could never match. Output binning had the same
  problem. The master now reports its own scale and the solver uses it, so any
  future setting that changes the geometry cannot break this again.

## 1.5.11

- **Fixed: SuperPixel together with Bayer drizzle produced a broken master** —
  a green, colour-noisy image, silently, with no warning. The two settings are
  alternatives, not a combination: SuperPixel avoids interpolation by combining
  each 2x2 sensor cell, Bayer drizzle avoids it by dropping the raw sensor
  samples. Asking for both left the drizzle canvas at half the size it should
  have been, so the colour planes were starved. Bayer drizzle now ignores the
  Debayer setting (nothing is debayered in that mode anyway) and the interface
  says so. If you want SuperPixel, untick Bayer.

## 1.5.10

- **Output binning.** A new setting combines each NxN block of the finished
  master into one pixel. If your pixel scale is finer than the seeing supports —
  the normal case for a long focal length on small pixels — the extra pixels are
  only spreading the same photons thinner, and binning trades that back for
  depth. Measured on 900 frames at 0.28"/px with 2.62" stars (9 pixels across a
  star, where 2 is enough): 3x3 binning took a faint galaxy from 0.77 to 1.44
  signal-to-noise per pixel, with stars still 3 pixels wide. Applied last, so it
  changes nothing about how the stack is built.
- Uncovered pixels are excluded from the binning average, so the crop border
  does not darken.

## 1.5.9

- **The Bayer pattern is read from your camera's header.** The interface never
  had a CFA setting, so every stack was debayered as RGGB. If your sensor is
  BGGR, GRBG or GBRG, your colours were wrong and there was no way to fix it.
  There is now a "CFA pattern" setting, defaulting to Auto, which reads
  BAYERPAT from the first light and tells you what it found.
- **Folders and file names with accents work.** An account name like
  `C:\Users\José\...` previously broke reading lights, writing the scratch file
  and saving the master.
- Files that cannot be read now say why. A tile-compressed (`.fz`) or
  multi-extension FITS is named as such instead of reporting a confusing
  dimension error, and a malformed header card names the keyword. `.fts` files
  are recognised alongside `.fits` and `.fit`.
- Trail rejection no longer costs a second pass over the whole stack. Frames are
  checked for satellite and plane trails while they are being registered, so a
  trailed frame is dropped before the first integration instead of after it.
  Around 250 s off a 900-frame run with trail rejection on. Measured over 300
  frames the master is unchanged by it: 512 → 511 stars, FWHM 8.91 → 8.93,
  noise 2.98 → 2.98.
- Large stacks use more of the graphics card. The GPU band was sized to 55% of
  free video memory regardless of stack size, which left a 900-frame run below
  the point where the card runs at full speed; it now takes up to 75% when — and
  only when — the band would otherwise be too short. 900 frames: 136.6 s →
  127.2 s, identical master. Smaller stacks are unaffected.
- The update check now runs by itself when the app starts and shows what changed
  before asking whether to install. The "Check for updates" button is gone.

## 1.5.8

- Autocrop was throwing away half the sensor. A pixel had to be covered by 90%
  of the stack to survive, which is nearly free on a perfectly tracked session
  and brutal on any session where the field drifts. The default is now 75%: on
  900 real frames the master went from 3.80 to 7.87 megapixels and the star
  count from 245 to 542, for 0.01 more noise and no change in FWHM. The slider
  added in 1.5.7 still lets you pick your own trade.

## 1.5.7

- The seeing exponent used by PSF weighting is chosen per stack instead of being
  fixed. Fixed, it let a handful of frames dominate and capped the effective
  depth at 256 of 900 frames on a session where the seeing improved: 42% less
  noise at 900 frames.
- Autocrop coverage threshold is exposed as a slider.

## 1.5.6

- Trail detection tests that a candidate is a *sharp bright* line. It was
  flagging 214 of 300 frames and carving a band through the target; now it flags
  10 of 300 and leaves the target alone.
- A frame carrying a trail is dropped from the stack rather than having its
  pixels overwritten with the reference, so trail repair can no longer leave
  scars.
- Plate solving works on drizzled masters again.

## 1.5.5

- Frames were being averaged in as zeros wherever they did not cover a pixel, so
  the master's background tracked coverage and seams between frame footprints
  showed as broad diagonal bands. On 500 real frames the background went from a
  31→72 ADU ramp to flat, and the star count from 412 to 1001.

## 1.5.4

- Fixed a graphics-memory leak of about 540 MiB per stack. Enough stacks in one
  session exhausted the card and stalled or crashed the machine.

## 1.5.3

- Abort works during frame analysis, not only during stacking.

## 1.5.2

- Reverted the 1.5.1 trail cap: it removed a real, visible trail on some frames.

## 1.5.1

- Trail rejection rolls back implausibly large masks.

## 1.5.0

- Trail rejection stopped over-flagging: the minimum trail length scales with
  the sensor instead of being a flat 15 pixels.

## 1.4.1

- Clear message instead of a silent crash on CPUs without AVX2.
- Thermal governor acts before the GPU throttles rather than after.

## 1.4.0

- Registration now runs while the GPU is still working on later frames, instead
  of waiting for the whole batch.

## 1.3.0

- Faster cosmetic correction, drizzle and trail patching. 200 frames, full
  quality options: 2m00 → 1m41, with an identical master.

## 1.2.0

- Trails are detected at any angle, and the detection runs on the GPU.
- PSF-signal frame weighting.

## 1.1.9

- Abort button. An aborted run keeps its checkpoint, so Resume continues it.
- Darks and flats can be given as folders.
