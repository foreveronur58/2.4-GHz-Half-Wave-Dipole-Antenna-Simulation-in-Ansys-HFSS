# 2.4 GHz Half-Wave Dipole Antenna (HFSS)

A simple half-wave dipole antenna designed and simulated in Ansys HFSS (2025 R2.4 Student). This is the first step of a larger project: a 4-element linear dipole array.

## Goal
Design a dipole that resonates at 2.4 GHz (ISM band) and is well matched to a 50 ohm system.

## Background

### Wavelength and antenna size
A radio wave repeats itself in space. The distance of one full repetition is the wavelength:

lambda = c / f

At 2.4 GHz this gives about 125 mm. An antenna radiates efficiently when its size is comparable to the wavelength. A half-wave dipole is a straight wire of length lambda/2 (about 62.5 mm at 2.4 GHz) fed in the middle. The current along the wire forms a standing wave: zero at both ends, maximum at the center, which is half of a sine period. This is why the antenna is called "half-wave" even though the wire itself is straight.

### Why the wire is shorter than lambda/2
The lambda/2 formula assumes an infinitely thin wire. A real wire has a radius, and the fields at the open ends extend slightly past the metal (the "end effect"), so the antenna behaves electrically longer than it is physically. To compensate, the physical length is made shorter than lambda/2. For a thin wire the usual shortening is around 5 %, but this model uses a relatively thick wire (1 mm radius), a 2 mm feed gap and a lumped port, so the simulated antenna needed about 11 % shortening: the total length ended up at 55.4 mm (about 0.44 lambda) instead of 62.5 mm, including the feed gap. The exact value was found in simulation: the first guess resonated at 2.33 GHz, and since resonant frequency is inversely proportional to length, the arms were scaled by 2.33 / 2.4.

### S-parameters and return loss (S11)
S-parameters describe how power moves in and out of a port. S11 is the ratio of reflected power to incident power at the antenna feed, usually shown in dB:

S11 (dB) = 10 log10(P_reflected / P_incident)

A low value means that most of the power enters the antenna instead of bouncing back. The reflection depends on how well the antenna input impedance matches the 50 ohm system (cables, connectors, instruments):

Gamma = (Z_antenna - 50) / (Z_antenna + 50)

Rules of thumb: below -10 dB is acceptable (about 10 % reflected), below -15 dB is good. The frequency where the S11 dip is deepest is the resonant frequency. The frequency range where S11 stays below -10 dB is the usable bandwidth.

### Gain, directivity and radiation pattern
An antenna is a passive device, it does not amplify. Gain describes how much the radiated power is concentrated in a given direction compared to an isotropic radiator (an imaginary source that radiates equally in all directions), so it is measured in dBi:

Gain = Directivity x Radiation efficiency

- Directivity describes only the shape of the pattern (how focused it is).
- Radiation efficiency is the fraction of the input power that is actually radiated (losses reduce it).
- Realized gain also includes the loss from impedance mismatch (S11).

The radiation pattern shows the gain in every direction. A dipole radiates strongly in the plane perpendicular to the wire and has a null along the wire axis, which gives the donut shape. Its theoretical gain is 2.15 dBi. To get a narrower beam (a higher gain in one direction), several elements are combined into an array. Changing the phase between the elements steers the beam, which is the principle behind phased arrays.

### Simulation setup
- Radiation boundary: simulates open space, waves leave the model and do not reflect back. It is placed at least a quarter wavelength from the antenna.
- Lumped port: 50 ohm excitation placed in the feed gap.
- Adaptive meshing: the solver refines the mesh until the S-parameters stop changing (Delta S below 0.02).

## Design
- Wavelength: lambda = c / f = 300 / 2.4 GHz = 125 mm, so lambda/2 = 62.5 mm in free space
- Real dipoles resonate slightly shorter than lambda/2 because of wire thickness and the feed gap
- First guess: arm length 27.5 mm, which resonated at 2.33 GHz (arms too long)
- Resonant frequency is inversely proportional to length: 27.5 x (2.33 / 2.4) = 26.7 mm
- Final geometry:

| Parameter | Value |
|---|---|
| Arm length (each) | 26.7 mm |
| Wire radius | 1 mm |
| Feed gap | 2 mm |
| Total length | 55.4 mm (~0.44 lambda) |
| Material | Copper |
| Excitation | Lumped port, 50 ohm |
| Boundary | Radiation (open region) |
| Sweep | 2 - 3 GHz |

![Model](images/model.png)

## Results

| Metric | Value |
|---|---|
| Resonant frequency | 2.39 GHz |
| S11 at resonance | -17.8 dB |
| Reflected power | ~1.7 % |
| Peak gain | 2.52 dBi |

A free-space half-wave dipole has a theoretical gain of 2.15 dBi. The small difference comes from simulation settings such as mesh and angular sampling.

### Return loss (S11)
![S11](images/s11.png)

The -17.8 dB result means the antenna input impedance is close to, but not exactly, 50 ohm (about 65 ohm), so a small part of the power is reflected at the feed.

### 3D radiation pattern
![3D pattern](images/pattern3d.png)

The pattern is a donut shape: maximum radiation in the plane perpendicular to the wire, and a null along the wire axis.

## Tools
- Ansys HFSS 2025 R2.4 Student (Driven Modal solution)

## Next steps
- Parametric sweep of arm length
- 2D pattern cuts and half-power beamwidth
- 4-element linear array and phase steering
- Build a real dipole and measure S11 with a NanoVNA

## Files
```
hfss/    HFSS project (.aedt)
images/  model, S11 and pattern screenshots
data/    exported S11 data (CSV)
```
