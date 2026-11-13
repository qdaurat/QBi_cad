# QBi — Design Requirements

> Source of truth for the design. Rough bullets are fine.
> For each item, mark the **Type**:
> - **HARD**: must meet; the design is wrong if it doesn't
> - **TARGET**: aim for it; trade-offs are OK if explained
> - **OPEN**: Claude proposes a value and justifies it in the design note
>
> Leave a cell empty or write `TBD` if you don't know yet.
> Units: mm, kg, N·m, rad/s (or rpm, if stated), °.

---

## 1. Robot level

HARD:
This is a 12 dof robot using Feetech STS3215 7.4V servos, a 5200mAh 50C 2S LiPo Battery, a RPi5 8Gb with its custom power hat (PHAT board) to do power management and communication protocol translation.
There are many sensors in this hobbyist robot: a RGB camera module 3 WIDE from Raspberry, a RPLiDAR C1 from Slamtek and a BNO085 9-axis IMU.
There is also a set of 2 speakers with its microphone.
The robot function is to navigate around a mapped envionment, follow a person if it sees one and bark at it.
Leg configuration: The servos are direct drive (one servo axis at hip\_aa axis, one servo axis at hip\_fe axis, one servo axis at knee_fe axis). For simplicity.
Jumping / dynamic behavior: no, we won't be able to do that with the motors we have
Budget less than $600 not including the PLA filament.


TARGET:
Between 3 and 5lbs total mass
Payload is 1 to 2 lbs but not important yet
Body length 250mm max, width 250mm max and height 250mm max — **body only**; the legs sit visibly outside the envelope (like Spot / Stanford Pupper v3)
Standing height: whatever is optimal with the 90mm thigh / 105mm shank (80mm is no longer a constraint). Claude proposes ~170mm hip height (hip\_fe axis to ground, ≈150mm hip to ball center), see §9
hip spcaing front rear \~200mm, depends on how compact you can make the body
hip spacing \~180mm (you'll have to work on the support traingle during the gait to see what geometry works best with the cneter of mass you'll achieve)
top speed i don't really know but trying to hit 1Hz at a trot gait (so 2 legs diagonal raised at the same time) would be cool (pretty standard from what I understand)
runtime battery \~30min


**Other robot-level notes:**

- Estimated mass from locked hardware + PLA is ~2.0–2.1 kg (~4.5 lb). The 3 lb lower bound is not reachable (non-printed parts alone are ~1.4 kg). Payload is treated as 0 for v1 sizing.
- Expect a realistic trot of ~0.6–1.0 Hz with 20–30mm step height; 1 Hz is at the edge of the servo's no-load speed (~4.7 rad/s).

---

## 2. Leg

### 2.1 Architecture


HARD
DOF per leg: 3
Knee direction backward 
Joint order: hip aa then hip fe then knee fe (it's a TTL UART daisy chain)
actuator location: at each joint axis, direct drive
hip length: 40mm
thigh length: 90mm
shank length: 105mm (knee axis to squash ball center — TBC once the foot STEP is in)
foot type: squash ball (in STEP files)

TARGET:
all 4 legs are identical, so they work mirrored, making the build easier, less parts.

OPEN:
cable routing
leg compacity
running simulation on the leg material (PLA 3D printed)
hardstop placement

|

### 2.2 Joint range of motion and performance

HARD: 
hip\_aa: +/-30deg from zero (horizontal in that case)
hip\_fe: +90deg from zero (it goes up to the back of the robot until it is horizontal)
knee\_fe: -180deg from zero (it goes to the front of the robot until it is vertical, if hip\_fe is still at zero)

OPEN:
peak torque, max speed and ratios can be determined from the servos specs, whatever headroom we have we can use safely

Zero position definition : leg straight down = 0°

- ROM above confirmed as HARD (2026-11-12). Design consequence: a −180° knee fold is only possible if the shank folds *beside* the thigh (lateral offset between thigh and shank planes), not in-plane. hip\_fe has no negative (forward) travel, so the gait and stand-up behaviours must work with the thigh at 0…+90°.

### 2.3 Loads and robustness

HARD:
design load case: it needst o be able to have at least once its weight on one leg
Safety factor everywhere is minimum 2
hardstops required: yes, inherent to the ROM of the leg design. We'll have mechanical and software hardstops. Only worry about mechanical here.

TARGET:
Fall / impact survival expectations : it's small and will be slow so no need to worry to much about that

OPEN:
leg mass target: up to you, the servos and PLA will dictate most of the weight by default but up to you to reduce as you'd like


**Other leg notes:**

- Proposed interpretation of "SF ≥ 2" (Claude, pending confirmation):
  - **Structure (printed parts, fasteners):** SF ≥ 2 on the full-body-weight-on-one-leg case, using orientation-appropriate PLA strength (interlayer/Z strength where load crosses layers).
  - **Actuators:** SF ≥ 2 vs stall torque on the trot case (½ body weight × 1.5 dynamic factor per stance leg). The single-leg full-weight case is a survival case for the servo (may yield/sag, must not break).
  - Reason: applying SF 2 on actuators for the single-leg case would need ~2.5–3.5 N·m at the knee, above the STS3215 stall (~1.9 N·m) at any usable stance.
- Knee torque vs hip-to-ball-center height (2.1 kg robot, 90/105 legs, foot under hip):

  | Hip to ball center | Knee lever arm | Trot case | Full weight, one leg |
  |---|---|---|---|
  | 110mm | 80mm | 1.23 N·m (65% stall) | 1.64 N·m (86%) |
  | 150mm | 62mm | 0.96 N·m (50%) | 1.28 N·m (67%) |
  | 170mm | 48mm | 0.74 N·m (39%) | 0.98 N·m (52%) |

- Joint support: each joint should be supported on both sides of the servo (output horn + rear idler boss with a bearing) so the servo output shaft does not carry the leg bending moment.
- Thermal: PLA softens at ~55–60°C; servo cases under sustained stance load can approach this. Watch creep at clamped bosses near servos (PETG is a fallback for servo brackets if it becomes an issue).

---

## 3. Locked hardware

RPi5
Custom Power HAT (PHAT) Board made in KiCAD
Speakers
RPLiDAR C1
Camera Module 3 WIDE
IMU BNO085
Battery 2S 50C 5200mAh LiPO
Feetech STS3215 7.4V — powered directly from the 2S pack (6.4–8.4V); 8.4V tested OK by Quentin. The PHAT does not regulate servo voltage.
Squash balls for feet

STEP files for the servo (+ brackets/horns) and squash ball: to be added to the repo (pending, 2026-11-13).

---

## 4. Manufacturing

HARD:
Primary process: 3D Printing
Printer: Flashforge Adventurer 5M Pro
Materials: PLA
Min wall thickness: 3.0mm
min hole/feature size: M2 screws are the smallest screws in the catalog


Target:
Achievable tolerance: with 3d printing it's about +/-0.2mm 
Print orientation constraints: try to reduce support need for a 3D printed part but they are allowed
inserts: i'd like to have none but i'm okay with it for critical chassis fasteners


---

## 5. Interfaces

HARD
leg -> mounting : fasteners and positive features for precise positioning (you can use dowel pins or features in the 3d printed parts up to you 
body frame concept: 3d printed chassis: can be a multitude of parts assembling together or just one big rigid body.
cable routing is external and should have an emphasis on being easy to achieve in case of dissassembly needed.
wire gauge: regular TTL 3 wire JST connector cable \~150mm long
  - Note: STS3215 servos daisy-chain power through these thin cables; a leg's first cable can see ~8A peak. Recommended: one branch per leg from the PHAT (4 chains of 3), and verify 150mm is enough with slack across rotating joints.
battery needs to be removed from the bottom of the robot (lower center of mass). we can use a screwdriver to undo a couple screws and reach the battery enclosure.

OPEN:
no sealing or dust ingress work needs to be done here


---

## 6. Preferences and standards

HARD:
I have a notation standard: Example: A 3D printed part lives in QBi\_3DP and will be names QBi\_3DP-00X-A-leg\_thigh\_something\_something
So there is the nature of the part first (QBi\_3DP) then the reference of the part (00X / it can be 001 or 023 or any number depending on how many parts there are) then the revision letter of that same part (for instance it's my first time designing the part so letter A but if I make a change to it after having released a version already with letter A then it becomes revision B) then a given description name of that part (leg\_thigh\_something\_something).
This standard works also for QBi\_ELE that has the electrical components and QBi\_HDW that has the fasteners, screws, spacers, bearings etc (off-the-shelf hardware from McMaster or Amazon for instance)
The same goes for QBi\_ASM which is for assemblies (for example, the servo module is actually an assembly of the servo itself, its 2 brackets and mounting screws, so you would have something like QBi\_ASM-002-A-Feetech\_STS3215\_Module. Keep the QBi\_ASM-001 for the full robot build :)


You can use only Metric screws. There are screws that come with the servo motors that are philips heads and other screws that I buy that are Torx head.

TARGET:
CAD conventions: try to always have your origin location in the right place, top plane and front plane intersection of the part / assembly you are mkaing and have these 3 planes at a strategic location (for instance the rotation of the servo motor or the center of mass of the robot)
Aesthetics/style: go for a simple, smooth curves robot shapes.


OPEN
Bearing sizes

CAD workflow (HARD, 2026-11-12):
- Claude models parts in Python (build123d / CadQuery). The Python source lives in `src/` and is the parametric source of truth.
- Deliverables are exported STEP (for Quentin in SolidWorks) and STL (for printing) into the matching QBi\_3DP / QBi\_ASM folders.
- Off-the-shelf part folders: servos and boards → QBi\_ELE; fasteners, bearings, spacers, dowels, squash balls → QBi\_HDW.
- Part numbers are assigned in `docs/parts_register.csv` before a file is created.


**Never do:**


-

---

## 7. Simulation

HARD:
I will need a URDF of the robot as some point and will want to do Reinforcement Learning of the gait in Isaac SIm/Lab as I believe it is the best and I have a 4090 NVIDIA GPU to run the sims.
When you finish a large build, run basic static simualtion to understand if a part will break or fatigue over time but also estimate how much inertia the robot has to reduce vibrations, jitter and instability of the gait.

TARGET:
Running a quick thermal simulation to estimate how warm the robot will run could be good to know.

OPEN:
collision geometry i don't know if I can run this on the RPi5 with everything that is already running.
  - Answer: collision geometry is only used by the simulator (Isaac on the 4090). The RPi5 only runs the trained policy (a small network), so it is not affected. Simplified collision shapes (capsules/boxes) will be exported alongside the URDF.
- Recommended early step: bench-test one servo with a leg (system identification of the STS3215's position control under load) to model it in Isaac for sim-to-real.

---

## 8. Scope of the first pass

What I want to see in the first leg design:
I want to see how you design for simplicity of printing and post printing clean-up and design for assembly. I also want to see how you handle cable routing.
I expect you to excell at respecting the constraints given but I'd like to see an elegant yet simple leg design. Not something just square and bulky.

-

What's out of scope for now:
The chassis and eletcircal compoennt is out of scope for the first leg design pass.

-

---

## 9. Open questions

Questions for Claude to propose answers to:

-

### Resolved (2026-11-12 review)

| # | Question | Decision |
|---|---|---|
| 1 | Standing height 80mm? | Not a constraint. Optimise with 90/105 legs → proposed ~170mm hip height to ground (~150mm hip to ball center, knee at ~50% stall in trot). |
| 2 | 250mm envelope scope? | Body only; legs outside, like Spot / Pupper v3. |
| 3 | Joint ROM | Kept as specified (hip\_fe 0…+90°, knee 0…−180°). Shank folds beside the thigh. |
| 4 | Servo voltage | Direct from 2S (up to 8.4V), tested OK. No regulation on the PHAT. |
| 5 | CAD tool | Python (build123d/CadQuery) → STEP + STL; Quentin reviews in SolidWorks. |
| 6 | Vendor STEP files | Quentin adds the servo + squash ball STEP files on 2026-11-13. |
| 7 | 3–5 lb mass | ~2.0–2.1 kg expected; payload treated as 0 for v1. |
| 8 | Servos: HDW or ELE? | QBi\_ELE (HDW = fasteners, bearings, spacers, dowels, feet). |

### Still open

- Confirm the SF interpretation in §2.3 (structure vs actuators).
- Shank length reference point: knee axis to ball center (assumed) or to ground contact?
