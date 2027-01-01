# Perineal Urethroplasty Trainer

A browser trainer for open urethral surgery through the perineum: two surgeons, one narrow wound, dorsal lithotomy position. You work with your right and left hands and direct an assistant, who holds, pulls, takes over and keeps the field dry. Tissue is divided cleanly only while it is held straight from both sides.

**Open it:** https://ns1289234328.github.io/demo/UrethroplastySim/

- Works in a current browser with WebGL, on a computer, tablet or phone. Nothing to install. On a phone, turn it sideways, choose a hand at the bottom, then drag on the picture.
- Controls: mouse and keyboard, touch, a pen, or a game controller. A second person can work the assistant's forceps on the same screen (Settings).
- Start with "Four hands", or press "Watch the demo" on any case to see it played through.
- Everything is in one file, `index.html`, so it can also be saved and opened offline.

## What is in it

**Basics:** four hands, traction and countertraction, tight quarters.

**Moves:** setting the needle, getting around the urethra, dorsal midline cut, apical sutures by the clock, running a graft edge, end to end anastomosis.

**Full length cases**

| Case | Stricture | Steps |
| --- | --- | --- |
| Dorsal onlay graft | Anterior: bulbar, 3.5 cm | 22 |
| Excision and primary anastomosis | Anterior: straddle injury, 1 cm complete block | 23 |
| Posterior dorsal onlay | Posterior: bulbomembranous, after radiation | 20 |
| Bulb to prostate anastomosis | Posterior: pelvic fracture, 3 cm gap | 31 |
| Buccal graft harvest | Left cheek | 8 |

Each case can be started at any step. At the end a report scores traction and countertraction, accuracy, tissue care, room for four hands, and flow, step by step.

## New in version 0.8

- Instruments and the needle stay in front of the tissue. They come to rest on what you see, go around it, or pass behind an edge with their tips only.
- The jaws open only as far as the tissue beside them allows.
- Forceps take hold where you can see their tips. If the spot rolls out of sight, they let go and take the next one you can see.
- After each bite the needle turns out of the tissue on the side where there is room for it.
- Hands come in from their own side and keep clear of each other. A hand that would cover the spot you work on turns to glass.

## New in version 0.7

- Turn the tips: scissors, forceps, clamps and the needle driver turn around their shaft, as they do when you turn your wrist or roll the rings between your fingers. A and D, the mouse wheel while you hold a button down, the round arrows on the screen, or the cross pad of a controller. The usual grasp is the default, and one press goes back to it.
- New step in two cases, and a drill of its own: get around the urethra. Closed curved scissors slide along the wall behind it, and you turn the curve so it follows. A cross section shows the tips while they are out of sight.
- Sewing is new. The needle is a real arc: its tip follows your pointer, it goes in where you press, curves through the tissue and comes out where you let go. Every bite shows how many mm it is off its marks, in and out.
- New drill: set the needle, six bites in six directions. "Four hands" has a short step for turning the tips.
- The left hand now brings the cut edge next to the graft, so both marks of a bite lie in plain sight. In the end to end anastomosis each suture goes through the two ends one after the other.

## New in version 0.6

- New full length case: pelvic fracture urethral injury. Free the bulb down to the block, control the bulbar arteries, divide and trim it, split the corpora with the blade, move the dorsal vein aside, take a notch from the lower pubis, cut down on the sound, shave the scar to pink lining, find the verumontanum, place eight sutures in the prostatic end and through the bulb, bring the bulb down and tie.
- The deep field is drawn: both corpora part under the assistant's pull, with the vein, the arteries, the bone, the scar and the prostatic end behind them.
- New errors to avoid: leaving the white line between the corpora, jerking the vein, slicing lining that is already pink, going deep at 6 o'clock where the rectum lies.
- A needle has to enter on the marked side of a bite, also when the bite is short.

## New in version 0.5

- Dilute methylene blue: once the urethra is open, sick lining is blue and healthy lining stays pink, so you can see how far the disease goes.
- Calibration by weight: set the bougie in the opening and hold still. It falls in by its own weight, or it hangs. In the dorsal onlay case the proximal end hides a tight ring, and you extend the cut until the lining is pink.
- Scar is stiff: under the forceps it lifts about half as far as healthy urethra, and the gauge rises sooner.
- End to end case: once the bulb is cut back to healthy tissue it bleeds. Press with gauze first, hold still, then go on.

## New in version 0.4

- The buccal graft is a soft sheet. It hangs from the forceps and its threads, folds if you let it, sticks to its bed, and is held by every stitch you place, where you placed it.
- The wall of the opened urethra gives where it is held. Each stay lifts its own spot, the sewn edge comes down onto the graft, and uneven bites leave a ripple.
- The cheek flap comes off strand by strand, folds over the forceps, and falls back when you let go.
- Tied sutures between two divided ends draw their own spot of both rims together.

## New in version 0.3

- A cut opens exactly where the knife went, and a stitch sits where the needle went in and came out. A cut off the midline, an uneven bite or an oblique end stays visible, and the next steps work with it.
- The forceps take one edge of a cut, never both. The other edge stays where it is.
- Instruments stop at the bed, the corpora, the skin edge and the cheek, also when no room is left.
- Urethra, muscle and cheek graft each have their own limits. A steady pull eases within seconds, so you take up the slack. Damage comes in stages: the tissue turns pale, then dark, then it gives way.
- Two gauges at the jaws: pull and squeeze. Pulling too hard and crushing are different errors. E and W, a pen or an analog trigger set the squeeze.
- Heat from the bipolar spreads after you let go, and fades.
- The cut edge of the spongiosum oozes along its length until it is sewn. Scarred ends do not ooze, healthy ends do.
- The knife cuts only edge first. A running suture that is drawn too tight gathers the edge.

## New in version 0.2

- Forceps have two arms that you can see open and close. The tips stop at the tissue, press a small dent into it, close on a fold and lift it.
- A gauge at the jaws shows the pull: light, good, too hard. The tissue stretches and turns pale as you pull. Too much, and the forceps slip off or the tissue tears.
- When the urethra rolls, the forceps let go and take the next hold on the side you can see.
- The film between urethra, muscle and tunica is drawn as a thin sheet with fine strands, limp when slack, white and flat when tight.
- While you sew, your left hand turns up the edge next to each bite, unless you are using it yourself.

## What has been tested (version 0.8)

- All five cases and all nine basics and moves play from start to finish with the scripted demo, with no errors, no slack cuts and no tears.
- In all of them we measured how far instruments and needle sink into the drawn tissue. Part of the samples more than 4 mm deep, before and after: needle 11% and 0.5%, working ends 14% and 0.5%, shafts 4% and 0.1%, tips 15% and 1.9%. Tips that hold a fold sit 1 to 3 mm inside it, and tips that go around the urethra pass behind it on purpose.
- Sewing steps in four cases and one drill were played with a scripted mouse, three of them also with a scripted finger at phone size. A bite aimed at its marks lands within 0.2 mm on average.
- Three dissection steps were played with a scripted mouse: the forceps found a visible hold each time, but many strands were cut slack.
- Not tested yet: a real phone or tablet, a pen, a game controller, and the two person mode. Please report what you find.

Measured in version 0.7, and not repeated for 0.8:

- Aimed 12 pixels off on purpose, a bite lands about 1 mm off, so the score follows your aim.
- Getting around the urethra without turning the tips gives a warning first, then a nick.

Measured in version 0.5, and not repeated since:

- The bougie, the longer cut and the gauze were also tried with a scripted mouse and a scripted finger at phone size, and with wrong moves on purpose: pushing, forcing the ring, letting go too soon. Each gave its message and its score.

Measured in versions 0.3 and 0.4, and not repeated since:

- The knife was drawn off the line on purpose: the opening followed it within 0.1 mm along the urethra, the skin and the muscle, and within 0.7 mm across the urethra. Bites placed 1 to 3 mm off their marks were drawn 0.3 mm from the pointer on average, at most 3 mm, where a bite has to stay on the tissue at an edge.
- The soft sheets lie still when nothing moves them, stay out of the bed, and recover after a hand that jumps at random. Once both edges are sewn, the running stitches close them to within 0.7 mm in both graft cases (up to 3.5 mm in version 0.3).
- A hold on one edge never took the other edge, and a hold on one divided end never lifted the other end.
- The dissection, opening, graft and closure steps were also played by a scripted mouse, some of them at phone screen size. It finished them, but it often cut slack strands, so it scored low in the dissection steps.

## Feedback

Press **Feedback** on the start page, write your note, then copy it. The page has no server and collects nothing. Progress is kept on your own device only.

If you run a training group, add your address to the link you share, and a "Send by email" button appears for your trainees: `https://ns1289234328.github.io/demo/UrethroplastySim/#fb=name@example.org`

Please do not enter patient information.

## Limits

Simplified teaching cases. They do not depict a specific patient. The anatomy is drawn for teaching and sizes are approximate. Pull and squeeze limits, the easing of a steady pull, heat, oozing, the stiffness of scar, the fall of the bougie, bite distances, scores and target times are our own teaching choices, and they have not been validated. The trainer does not replace supervised training, it is not advice for a patient, and scores must not be used for credentialing. No patient images or video are included. "Sources and limits" in the app lists the literature.

Third party parts and their licenses are in `THIRD-PARTY-NOTICES.md`.
