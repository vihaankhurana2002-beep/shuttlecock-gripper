# Robot gripper for shuttlecocks

New 3D-printable fingers for the open-source [SO-101 robot arm](https://github.com/TheRobotStudio/SO-ARM100), so it can pick up a shuttlecock by its cork without touching the feathers. Modelled in Fusion 360.

![Gripper holding a shuttlecock](pictures/1_gripper_holding_shuttle.png)

**Why:** I play badminton, and picking up shuttles after practice is a chore. It is also a nice problem for a gripper: a shuttle weighs about 5 g and needs only about 0.1 N of grip, but the arm's motor can push with far more than that. The fingers have to be gentle and still survive the motor.

**Status:** design only. It has not been printed or tested on a robot yet.

## Design choices
- **V-shape, not a curve.** A curved finger fits one cork size. Two 120 degree V's hold any cork from 25 to 28 mm on four lines.
- **The V's are tilted by 14.7 degrees,** because the jaw swings in an arc. This keeps both V's seated on small and large corks.
- **Grip the cork, not the feathers.** The feathers stay 2 mm clear of the pads.
- **Soft pads:** 1.5 mm TPU, glued on.
- **Original mounts kept,** so the fingers fit the SO-101 without changing the rest of the arm.

![Cork held in the pads](pictures/2_closeup_cork_in_pads.png)

## Does it fit?
Checked on the CAD model:

| Cork | Contact lines | Overlap | Gap to feathers |
|---|---|---|---|
| 25 mm | 4 | none | 2 mm |
| 26.5 mm | 4 | none | 2 mm |
| 28 mm | 4 | none | 2 mm |

![Fit check](pictures/3_fit_check_25_and_28mm.png)

## Is it strong enough?
Peak stress with the motor pushing at full torque (12 V motor, 2.94 N m) and the load at the fingertip. The limit is 25 MPa, a cautious value I assumed for printed plastic.

| Finger | 4 mm thick | 8 mm thick |
|---|---|---|
| Moving | 35.6 MPa, fails | **10.6 MPa, passes** |
| Fixed | 20.8 MPa, passes | **6.5 MPa, passes** |

So the fingers are 8 mm thick.

![Strength check](pictures/4_strength_4mm_vs_8mm.png)

The stress comes from a 2D finite element calculation in Python on the same outline as the CAD model.

## Limits
- The strength check covers the new fingers only, not the original mounts, the screws or the joint between them.
- Printed parts are weaker across their layers, so print direction matters.
- At full torque the motor could still crush the cork. The motor force has to be limited in software.
- The motor itself was not modelled in the clearance check.

## Next step
Print one set, fit it to an SO-101 arm and find the lowest motor force that still holds the shuttle.

## Files
- `cad/`: Fusion 360 file, STEP assembly, and STEP and STL files for each finger and pad
- `drawing/`: A3 drawing with sizes and tolerances (PDF)
- `pictures/`: the images on this page

![Drawing](drawing/drawing_preview.png)

## Licence
Apache 2.0, the same as the SO-101 arm. See `NOTICE.md` for what was changed.
