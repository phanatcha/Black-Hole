# Kerr Black Hole

![Unity](https://img.shields.io/badge/unity-%23000000.svg?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white)

A real-time spinning (Kerr) black hole built from scratch in Unity URP, ray-tracing every pixel through curved spacetime on the GPU. It's based on the same paper behind the black hole in Interstellar, and checked against the real physics.

## The Plunge
https://github.com/user-attachments/assets/fddc29da-2fa2-4b40-a863-714aed0b92a0 

## Without the Disk
https://github.com/user-attachments/assets/7992248c-7de9-49db-ae0f-705770fd85ae





## Simulation & Rendering Features
- General Relativistic Ray Tracing (from the *Interstellar* DNGR paper)
  - Light bent along null geodesics in Kerr-Schild coordinates
  - Adaptive Runge–Kutta (Cash–Karp) integration on the GPU
  - Checked against a double-precision C# reference
- Thin Accretion Disk (Novikov–Thorne / Page–Thorne)
  - Doppler beaming and gravitational redshift
  - Blackbody colour through the CIE 1931 colour matching functions




  - Orbiting streaks that keep the disk alive
  - Gas falling in from inside the innermost stable orbit
- Hot Accretion Flow (fitted to Sgr A*)
  - Synchrotron emission and absorption
  - Radiative transfer along each bent ray
  - Three views: Eye, Radio (EHT colour map) and Polarization
- Real Night Sky
  - 117,955 Hipparcos stars with true colours and brightness
  - NASA Deep Star Maps Milky Way
- Relativistic Camera
  - Aberration and Doppler shift from the camera's own motion
  - Eye-like automatic exposure (or manual EV100)
- The Plunge (after NASA SVS 14576)
  - Free fall from wherever you are
  - Two scripted falls: a plunge and a near-miss slingshot
  - Camera clock vs. far-away clock readout
  - Ends at the inner horizon, where known physics stops
- Tested
  - Closed-form Kerr geodesics, the photon ring and EHT ring sizes for M87* and Sgr A*

## Controls
The demo includes a fly-through camera and a scripted fall into the black hole.

| Keybinds | How it works |
| --- | --- |
| **W / A / S / D** | Move the camera Forward, Left, Backward and Right |
| **E / Q** | Move the camera Up / Down |
| **Hold Right Mouse** | Look around |
| **Left Shift** | Speed boost |
| **Mouse Scroll** | Increase/Decrease the base speed |
| **G** | Let go: stop thrusting and fall freely |
| **1** | Scripted plunge into the black hole |
| **2** | Scripted near-miss that slingshots back out |
| **R** | Reset the camera to where it started |
| **H** | Hide/Show the readout and closing message |
| **X** | Hide/Show the disk and hot gas so only the stars show |

## Packages
The black hole ships as a Unity package with a demo sample.

**Requirements:** Unity 6000.4 or newer, URP 17.4, Input System 1.19.

1. In Unity, open **Window → Package Manager**.
2. Click **+ → Install package from git URL…** and paste:
   ```
   https://github.com/phanatcha/Black-Hole.git?path=Packages/com.silkyseal.kerr
   ```
3. Open your **URP Renderer** asset, click **Add Renderer Feature** and choose **Kerr Renderer Feature**.
4. On that feature, set **Trace Shader** to `KerrTrace.compute` (in the package's `Runtime/Rendering/Shaders`).
5. In **Project Settings → Player**, set **Active Input Handling** to *Input System Package* or *Both*.
6. Back in the Package Manager, select **SilkySeal Kerr Black Hole → Samples → Demo → Import**, then open the `KerrDemo` scene.

## References
**Method**
- James, von Tunzelmann, Franklin & Thorne 2015, *Gravitational lensing by spinning black holes in astrophysics, and in the movie Interstellar* — [arXiv:1502.03808](https://arxiv.org/abs/1502.03808)
- Novikov & Thorne 1973, *Black Holes (Les Astres Occlus)*; Page & Thorne 1974, ApJ 191, 499
- Bardeen, Press & Teukolsky 1972, ApJ 178, 347
- Cash & Karp 1990, ACM Trans. Math. Softw. 16, 201
- Wyman, Sloan & Shirley 2013, J. Comput. Graph. Tech. 2(2), 1
- Ballesteros 2012, EPL 97, 34008
- Lagarde & de Rousiers 2014, *Moving Frostbite to Physically Based Rendering 3.0*
- Yuan, Quataert & Narayan 2003, ApJ 598, 301; Broderick & Loeb 2006, MNRAS 367, 905; Broderick et al. 2011, ApJ 735, 110
- Dexter 2016, MNRAS 462, 115; Rybicki & Lightman 1979, *Radiative Processes in Astrophysics*
- Mummery & Balbus 2022, Phys. Rev. Lett. 129, 161101
- Walker & Penrose 1970, Commun. Math. Phys. 18, 265; Himwich et al. 2020, Phys. Rev. D 101, 084020
- Levin & Perez-Giz 2008, Phys. Rev. D 77, 103005
- Perlin 2002, *Improving Noise*; O'Neill 2014, *PCG*; Jarzynski & Olano 2020, J. Comput. Graph. Tech. 9(3), 21
- Möller & Trumbore 1997; Kay & Kajiya 1986; Szirmay-Kalos et al. 2005
- Swirl streaks: [r/GraphicsProgramming — WIP Kerr Black Hole render engine written in VEX](https://www.reddit.com/r/GraphicsProgramming/comments/175lwfv/)
- The plunge: Schnittman & Powell 2024, [NASA SVS 14576](https://svs.gsfc.nasa.gov/14576)

**Data**
- Hipparcos catalogue: ESA 1997, ESA SP-1200, via [VizieR](https://doi.org/10.26093/cds/vizier) (CDS, Strasbourg)
- Milky Way: NASA/Goddard SVS, [Deep Star Maps 2020](https://svs.gsfc.nasa.gov/4851); Gaia DR2: ESA/Gaia/DPAC

**Validation**
- Gralla & Lupsasca 2020 — [arXiv:1910.12873](https://arxiv.org/abs/1910.12873), [arXiv:1910.12881](https://arxiv.org/abs/1910.12881); Teo 2003, Gen. Relativ. Gravit. 35, 1909
- Carlson 1995, Numer. Algorithms 10, 13
- Johnson et al. 2020, Sci. Adv. 6, eaaz1310
- Event Horizon Telescope Collaboration 2019, ApJL 875, L5; 2022, ApJL 930, L12
- Palumbo, Wong & Prather 2020, ApJ 894, 156
- Hamilton & Lisle 2008, Am. J. Phys. 76, 519
- Einstein 1936, Science 84, 506

**Music**
- Background music: [Now it's empty...](https://youtu.be/Rns_w4jiMuA?si=A3P6LpXCzjRYn47t) by Midwich Music
