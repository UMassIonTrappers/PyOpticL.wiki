**Modular Double Pass AOM** (Acousto-Optic Modulator), (aka **doublepass**), uses an acousto-optical modulator to diffract a laser beam twice. This is achieved by using a retroreflection mirror to send the modulated light back through the AOM for a second modulation. The angle shift introduced by the first pass is canceled, and the modulation frequency range is effectively doubled. This configuration is commonly used in Atomic, Molecular, and Optical (AMO) physics experiments.

The CAD design includes the following components:
1. Pair of input mirrors.
1. Half-wave plate (to control power to plate)
1. Polarizing Beam Splitter (PBS) cube 
1. Acousto-Optical Modulator with metal adapter to dissipate heat
1. Lens (focal length from AOM)
1. Quarter-wave plate to rotate the polarization of the light 1/4 once on each pass, allowing it to pass through the PBS.
1. Iris to block zeroth-order light
1. Retro-reflection mirror (focal length from lens, 2 focal lengths from AOM)
1. Pair of output mirrors
1. Fiber port output to system.

<p align="center">
<img src="https://github.com/user-attachments/assets/da429156-af38-42de-a8d9-111353d788fd" alt="doublepass_f50_real" width="55%" />
</p>

# Key Placement Details
- The lens should be positioned between the AOM and the retro mirror, a focal length from each.
- The quarter-wave plate should be placed between the retro mirror and the lens to minimize reflections from the lens surface, which could cause unwanted light leakage when the beam needs to be turned off.
- The iris should be carefully positioned to completely block the zeroth-order light, ensuring that only diffracted light is transmitted.
- The AOM must be mounted on a metal adapter to ensure proper heat dissipation. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/757cac1f-a153-4f19-8167-e627c591e1ea" alt="doublepass_f50_real" width="45%" />
  <img src="https://github.com/user-attachments/assets/5d332f5a-defc-4eb4-8ca6-a720dad9cfe6" alt="doublepass_f50_f100" width="45%" />
</p>



# Files and Drawings
[v2.0 doublepass](https://github.com/UMassIonTrappers/PyOpticL/blob/main/Designs/doublepass.py)

[v1.0 modular_doublepass.py](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/modular_doublepass.py)

## 50mm focal length
* [Doublepass_f50_topview.pdf](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Doublepass_Baseplate/drawing_f50/Doublepass_f50_topview.pdf)

* [Doublepass_f50.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f50.stl)

* [Doublepass_f50.step](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f50.step)

<img src="https://github.com/user-attachments/assets/1675a950-a1d9-447c-986e-cadd65448385" alt="doublepass_f50_drawing" width="50%" />

## 100mm focal length
* [Doublepass_f100_topview.pdf](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Doublepass_Baseplate/drawing_f100/Doublepass_f100_topview.pdf)

* [Doublepass_f100.stl](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f100.stl)

* [Doublepass_f100.step](https://github.com/UMassIonTrappers/PyOpticL/blob/v1-legacy/Design/Module/3DModel/Doublepass_Baseplate/Doublepass_f100.step)

<img src="https://github.com/user-attachments/assets/000ca010-1938-455d-a431-3024eef88f75" alt="doublepass_f100_drawing" width="50%" />

# Alignment Procedure

1. Clear out a space for all of your optics.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/a5dfefd1-e38d-478c-a973-038bf2b00901" />
</div>

2. Starting with the light coming out of the PBS, set up the AOM with the crystal facet normal to the beam path, making sure that the laser goes through the middle of the aperture in the AOM.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/3b03a331-522f-4ae4-90db-bfcf484c9929" />
</div>

3. Turn on the AOM at the maximum rated power with a frequency close to the target frequency.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/00065e62-442b-4887-bdbc-a678222b7956" />
</div>

4. Adjust the angle of the AOM to maximize the amount of power in the first-order diffracted beam; you might also need to adjust the lateral position slightly; bolt this down when you are finished.
   - We usually adjust the angle of our AOMs using KM100PM prism mounts, but if you want extra degrees of rotational freedom, then you can use one of the four-axis tilters from Newport.
   - Typically, we use the +1 order for our double-passes; this means that the frequency of the diffracted beam is increased from the frequency in the unshifted beam.
   - Note that for the Isomet AOMs, the positive diffraction orders are diffracted away from the SMA connector; the negative orders are diffracted toward the SMA connector.
   - You can check the datasheet for the AOM to find the target diffraction efficiency, but for red AOMs this will usually be ~80% and for blue it might be more like ~65%.
   - When the efficiency is optimized, you should try adjusting the frequency over the operational range of the AOM and make sure that the efficiency does not drop off towards the edges. You might have to adjust the angle of the AOM to keep the efficiency high over the target frequency range. When making this measurement, make sure the unshifted beam is totally blocked (e.g., with an iris).

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/6ead4028-4621-4030-b0de-4a1c52974e84" />
</div>

5. Turn off the AOM, and place a flat mirror at a distance of 2 × (focal length of lens in the double pass) in front of the center of the AOM. Adjust the angle of the mirror so that the reflected beam overlaps perfectly with the input beam.
   - **Note about lens choice:** the choice is a tradeoff between size and ease of alignment. A small focal length makes a tight setup but can be difficult to optimize. Recommend at least 50 mm, but 100 mm might be easier the first few times.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/e44aa764-1a74-4d23-a35f-8c583a4383e3" />
</div>

6. Place a quarter waveplate in front of the AOM at a distance of 0.5 × (focal length of lens in the double pass); adjust the angle of the waveplate to maximize the power that gets through the PBS.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/acc22ce1-1c71-43fd-a0e6-06beb2ba0da0" />
</div>

7. Here you have some options — pick whichever makes sense:
   - **a.** Fiber couple the beam that is transmitted through the PBS. For this you’ll need to add two mirrors and a fiber port; keep in mind you will also need an output fiber port. Note that you will take at least a ~60% power hit from coupling into the fiber.
   - **b.** Add two irises to mark the position of the beam transmitted through the PBS. Place them at two different points separated by some distance to mark the laser line.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/bb3d1d2e-0095-4e39-9d9c-79cb99da6bcd" />
</div>

8. Insert the lens at a distance of 1 × (focal length of lens). Precisely adjust the position of the lens to make sure that the angle of the beam is not affected by the presence of the lens.
   - If you fiber coupled the beam, make sure the fiber coupling is still optimal; if you used irises, make sure the beam still passes through the center of both.
   - It is important in this step to adjust only the position of the lens; by making sure the lens does not deflect the beam, you get the beam aligned precisely on the center of the lens. Doing this step well ensures good double pass efficiency and minimizes frequency dependence of the efficiency.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/d55f69dd-c34c-4ccf-b66a-6a1725c99d58" />
</div>

9. Insert an iris between the lens and the mirror; close the iris so that the unshifted (zero order) beam is blocked.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/cc363ded-3a8c-4606-9ef8-031b081a5508" />
</div>

10. Turn the AOM back on. Make sure the iris is open enough for the diffracted beam to get through. If everything was done correctly, the diffracted beam should now reflect from the mirror back along the same output path you set up in step 7.

<div align="center">
  <img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/a195d379-37b5-4190-9418-e7bcaddf0968" />
</div>

11. Set up a power meter to measure the efficiency of the double pass; ideally this should be (single pass efficiency)².
   - If you see something much less than this, go back to step 8 and re-adjust the lens.
   - If the efficiency is fairly close, you can try adjusting the angle of the AOM or the back mirror, but remember: tweaking these may make the double pass less insensitive to frequency adjustment.
