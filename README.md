# sb_zmx_viewer

**A viewer for Zemax OpticStudio lens designs. No OpticStudio licence needed.**

sb_zmx_viewer opens sequential `.zmx` and `.zar` lens files on Windows and Linux. It shows the full prescription and
a ray-traced layout, and it runs the analyses you need most when reviewing a design or getting it built: MTF, RMS
wavefront, relative illumination, field curvature and distortion, OPD fans, chromatic focal shift, PSF, spot diagram,
image simulation on a camera sensor, a tolerance sensitivity table, the best surface for a filter coating, best
focus, and a PDF report of the analyses for every configuration of a zoom.

It is a viewer only. It does not design or optimise, and it never changes your files. I have checked its numbers
against OpticStudio on several hundred real lens designs, ray by ray and analysis by analysis.

![Main window](screenshots/main_window.png)

---

## Contents

1. [Download](#download)
2. [Quick start](#quick-start)
3. [The main window](#the-main-window)
4. [Analyses](#analyses)
5. [Glass catalogs](#glass-catalogs)
6. [What it reads](#what-it-reads)
7. [Command line (Linux)](#command-line-linux)
8. [Limitations](#limitations)
9. [Support and terms](#support-and-terms)

---

## Download

Get the program for your system from the **[latest release](../../releases/latest)**:

| Platform | File | Notes |
|---|---|---|
| Windows 10 / 11 (64-bit) | [`sb_zmx_viewer-windows-x64.exe`](../../releases/latest/download/sb_zmx_viewer-windows-x64.exe) | one file, nothing to install |
| Linux (x86-64) | [`sb_zmx_viewer-linux-x86_64`](../../releases/latest/download/sb_zmx_viewer-linux-x86_64) | one file, nothing to install; built on a current distribution |

Each program is one file with everything inside it: the glass catalogs, a demo design and all it needs to run. You
do not need Python, OpticStudio or an internet connection. This guide is also available as a [PDF](README.pdf).

---

## Quick start

1. **Download** the file for your system.
2. **Run it.**
   - **Windows:** double-click `sb_zmx_viewer-windows-x64.exe`. The program is not code-signed, so Windows
     SmartScreen may warn you the first time: click **More info ▸ Run anyway**. The first start takes a few seconds
     while it unpacks.
   - **Linux:** make it executable and start it:
     ```
     chmod +x sb_zmx_viewer-linux-x86_64
     ./sb_zmx_viewer-linux-x86_64
     ```
3. **Try the demo:** **File ▸ Open demo ▸ sb_double_gauss demo** opens a 6-element 50 mm F/2 Double Gauss that comes
   with the program.
4. **Open your own design:** drag a `.zmx` or `.zar` file onto the window, or use **File ▸ Open** (Ctrl+O). On Linux
   you can also give the file on the command line: `./sb_zmx_viewer-linux-x86_64 mylens.zmx`. A large design shows
   its progress while it opens (**Cancel** keeps the design you had).
5. **Run an analysis** from the **Analysis** menu, or the Analysis drop-down on the toolbar. Each one opens in its own
   window and follows whatever design is loaded.

---

## The main window

- **Header:** the design's name and title, then the key numbers: EFL, F/#, entrance pupil, field, image size, total
  track, back focal length, lens mass and wavelengths.
- **Notes on this file:** a small box at the right of the Fields row. It only shows when there is something you
  should know about the file, e.g. a missing glass, a surface type that can't be modelled, a field the lens can't
  reach, an image surface that isn't at an image, or a design that names coatings. Hover over it to read the notes.
- **Layout:** the lens section with real rays for every field.
- **Tables:** under the layout. Drag the divider to make them taller or shorter.
- **Appearance:** View ▸ Appearance: light, dark, or follow the desktop. The choice is remembered.

### Layout

| Action | How |
|---|---|
| Zoom | mouse wheel, Ctrl+= / Ctrl+- |
| Pan | drag |
| Zoom to a box | right-drag |
| Fit the lenses / fit everything | double-click, or **View ▸ Fit lenses** (F) / **Fit all** (Shift+F) |
| Details of a lens, surface or air space | click it (**View ▸ Inspector**, Ctrl+I, lists everything about it) |
| Plane drawn | the **Auto**, **Y-Z**, **X-Z** buttons on the left |
| Rays per field | the **5 / 7 / 0 / 3 rays** button on the left (0: no rays) |
| Labels | **View ▸ Surface #** and **Lens #** |

Red ticks mark the ray-traced clear apertures. Dashed rays are virtual. Mirrors, fold mirrors, prisms, central
obscurations and spiders are drawn as they are. Surface apertures and obscurations are drawn as heavy lines where
they stop light in the section. A finite object surface is drawn like the image surface.

### Selecting a lens or an air space

Click a lens, a surface or the gap between two lenses. It is highlighted on the drawing, with its edge thickness
drawn and labelled at the height where it is measured. The **Inspector** (View ▸ Inspector) lists its centre and edge
thicknesses, apertures and sags, and its row is selected in the tables. The **Air spaces** tab gives the centre and
edge thickness of every gap. These are the numbers you need to design spacers and retainers.

![An air space selected](screenshots/air_space_selected.png)

A selected lens shows its centre and edge thicknesses on the drawing. The Inspector gives its faces, clear and
mechanical apertures, material, volume and mass. The **Elements** tab lists the same for every lens.

![A lens selected](screenshots/lens_selected.png)

**3D layout** (**View ▸ 3D layout…**, Ctrl+3, or the **3D** button): shaded, see-through lens solids with rays traced
in 3D. Surface apertures, obscurations and a finite object surface are drawn as in the 2D layout. Drag to rotate
(about whatever is in the middle of the view, like a CAD program), wheel to zoom about the cursor, right-drag to pan,
double-click to fit.

![3D layout](screenshots/layout_3d.png)

### Tables

| Tab | Contents |
|---|---|
| **Lens data** | one row per surface: radius, thickness, material, index, conic, aspheric terms, clear and mechanical apertures |
| **Elements** | one row per lens: centre and edge thicknesses, diameters, volume and mass |
| **Air spaces** | one row per air gap: centre and edge thicknesses |
| **Materials** | every glass used: catalog, nd, Vd, density, index at each wavelength |
| **System** | EFL, F/#, working F/#, NA, pupils, track, BFL, ray aiming, fields, wavelengths |

![Elements table](screenshots/elements_tab.png)

Columns marked **ZMX** come straight from the file. The others are worked out by the viewer. **Actual clear
semi-dia** is the ray-traced beam footprint on each surface, over all fields and wavelengths. **Aperture** says
**OPEN** where the file's semi-diameter is larger than the beam needs. **Apertures as** switches between
semi-diameters and diameters.

### Editing the lens data

Double-click a radius, thickness, material, aperture or conic in **Lens data**, type a new value and press Enter.
This is useful to see how a lens performs when built to its measured values. The layout, tables and every analysis
update straight away. Edited values are shown in bold, and **File ▸ Revert lens edits** puts them all back. Edits
last for the session only. An analysis window still calculating for the old lens stops and starts again. The file
that was opened is never changed.

To keep an edited or refocused design, use **File ▸ Save edited design as… (Ctrl+Shift+S)**. It always asks for a
new name and refuses the file that was opened. Only the changed values are written into a copy of the opened file's
text, and the result is read back and compared with the lens shown before it is saved.

### Zooms and other multi-configuration designs

A **Configuration** box appears next to the aperture options. **Ctrl+PgUp / Ctrl+PgDn** step through the
configurations. Everything follows the configuration shown. A **Configurations** tab lists the key numbers and every
moving thickness for all of them.

### Exports

**Export ▸ DXF** (lens cross-section for CAD), **SVG** and **PNG** (the layout), **CSV** (the current table or all
tables). Every analysis window also has **Export CSV…** and **Save image…**.

---

## Analyses

Each analysis calculates when its window opens, and again whenever the design changes (a new file, another
configuration, a refocus, a lens edit). If you change one of the window's own settings, press **Update** (it turns
to the accent colour), double-click the plot, or press Enter in a number box.

Each analysis window's title names the design's file (and the configuration, where there are several), so the
windows of several viewers open at once can be told apart.

**Defaults**, beside the run button of every analysis window, keeps that window's settings from one run of the
program to the next. **Save these settings as the defaults** stores the window as it is shown (the MTF's frequency
range, sampling, what is drawn), and it then opens that way every time. **Back to the program's defaults** forgets
them.

### MTF (Ctrl+M)

Diffraction MTF (FFT), polychromatic or single wavelength, tangential and sagittal for every field, with the
diffraction limit. The line under the plot gives the RMS wavefront error per field. Hover over a curve for values.
The window opens at a quarter of the design's diffraction cut-off, so a slow lens such as a projector shows its whole curve.
Pupil sampling starts at 128 × 128, with Auto or up to 1024 × 1024 if you need it. For an afocal design the MTF is in
cycles per angle unit.

![MTF](screenshots/mtf.png)

### Through-focus MTF (Ctrl+Shift+M)

MTF at one frequency against focus for every field, with a table of each field's peak. For an afocal design the
focus is in diopters.

![Through-focus MTF](screenshots/through_focus_mtf.png)

### Relative illumination (Ctrl+R)

Illumination across the field relative to its brightest point. It includes the cos⁴-type fall-off, pupil aberrations
and vignetting, and a cos⁴ curve is drawn for reference. Vignetting can follow the file's vignetting factors, its
surface apertures, or the glass edges only. The field points are worked out on several CPU cores where that is
faster. If the light reaches the image collimated (nothing with power before it), the window says the relative
illumination is not defined.

![Relative illumination](screenshots/relative_illumination.png)

### Field curvature and distortion (Ctrl+D)

Tangential and sagittal focus shift, and F-Tan(θ) or F-θ distortion, against field for every wavelength, with the
full table underneath. The file's vignetting factors can be applied (off by default, as in OpticStudio). For an
afocal design the shifts are in diopters.

![Field curvature and distortion](screenshots/field_curvature_distortion.png)

### OPD fan (Ctrl+E)

Optical path difference across the pupil for every field and wavelength: a tangential (Py) and a sagittal (Px) plot
per field, laid out like the PSFs and spot diagrams. All the fans are on one scale. The scale is written at the top
and on the axes of every plot, in waves up the side and the pupil from −1 to +1 underneath. Under each field are its
peak-to-valley and largest OPD. The mouse wheel on a fan changes the scale of all of them, and Ctrl + wheel changes
the size of the plots. In a narrow window the fields wrap onto further rows.

![OPD fan](screenshots/opd_fan.png)

### Chromatic focal shift (Ctrl+K)

The paraxial focus at each wavelength relative to the primary wavelength, with the diffraction-limited range.

![Chromatic focal shift](screenshots/chromatic_focal_shift.png)

### PSF (Ctrl+Shift+P)

The Huygens point spread function of each field in the design. They are all on the same scale (one window and one
sample spacing, each centred on its chief ray, with a scale bar), so you can compare their size. You can choose the
window width (or Auto), all wavelengths or the primary only, √ / linear / log display, and whether each PSF is scaled
to its own peak or all to the brightest. The mouse wheel on a PSF zooms them all together, and Ctrl + wheel anywhere
in the plot area changes the size of the pictures. The table lists the Strehl ratio and 80 % energy radius of each field. In a narrow window the
pictures wrap onto further rows.

![PSF](screenshots/psf.png)

### Through-focus PSF

The PSF of one field at several focus positions (5 to start with, up to 10), side by side on one scale. The focus
range is automatic or typed in, and you choose the gap that moves as in the through-focus MTF. Each picture is
centred on the chief ray at that focus, with its Strehl ratio and 80 % energy radius.

![Through-focus PSF](screenshots/through_focus_psf.png)

### Spot diagram (Ctrl+Shift+D)

Where the rays of each field land on the image surface. All the spots are on the same scale, with a colour per
wavelength and a scale bar. Each one is centred on its chief ray, or on its centroid if you choose that with
**Centre**.

- **Ray density** is the number of rings of the hexapolar pattern over the pupil, as in OpticStudio.
- **Rays** chooses between each field's vignetting factors (OpticStudio's spot diagram) and the surface apertures and
  clear semi-diameters (as the relative illumination uses).
- The **Airy disc** of each field is drawn for size.
- **Marker** sets the size of the dots, and **Window** the width shown (or Auto).

Under each picture is the centre the radii are measured from (chief ray or centroid) with its position on the image,
then the RMS and the GEO radius. The mouse wheel on a spot zooms them all together, and Ctrl + wheel anywhere in the
plot area changes the size of the pictures. The table lists the RMS and GEO radius of each field, its x and y sizes, centroid, Airy radii and how
many rays got through. For an afocal design the spots are in angle. With every wavelength at the same weight and a
uniform pupil, the numbers match OpticStudio's to its last digit.

![Spot diagram](screenshots/spot_diagram.png)

### Match OpticStudio

**Analysis ▸ Match OpticStudio** is off by default. In a few places OpticStudio works a result out in its own, less
exact way, and the viewer gives the exact answer. Turn this on if you want OpticStudio's numbers instead, e.g. to
compare number for number. Each window it changes says so in its title. It covers:

- the Huygens PSF and Strehl ratio in a slow beam with large ray aberrations or on a tilted image (OpticStudio uses
  plane wavelets with a narrow image grid, a shortened wavelet radius and a cos² factor), and the wavelength weights
  of a polychromatic PSF;
- the rays of the spot diagram: at a wavelength of lower weight OpticStudio traces a thinner pattern (rings spaced
  1 / √weight wider, so that wavelength's spot and the GEO radius shrink with its weight), and for an apodised pupil
  it moves the rings. The viewer traces the full pattern and weights the rays;
- the frequency grid of the FFT MTF (OpticStudio's axis is 1 / N short at pupil sampling N, and it interpolates
  between whole pupil-cell shifts);
- the exit pupil and OPD fan for a distant object with object-height fields (OpticStudio puts the exit pupil at
  1e10);
- field curvature with the image inside a glass (OpticStudio reduces the distance to air unless the image surface
  names the glass);
- distortion where the chief ray crosses the axis (OpticStudio lists the height unsigned).

### Image simulation (Ctrl+U)

What a camera behind the lens would record. A built-in USAF 1951 chart, or any picture of your own, is imaged through
the lens onto a sensor with diffraction, aberrations, distortion, relative illumination, lateral and axial colour,
and pixel averaging. The **Resolution** tab reads the finest USAF element resolved at the centre, edges and corners.
You choose the sensor (or **Custom** pixel size and count), how big the picture is in the scene, the quality, and a
focus offset. **Save image…** saves the result at full resolution.

![Image simulation](screenshots/image_simulation.png)

### Sensitivity (Ctrl+T)

A one-click tolerance sensitivity table. Each lens group is decentred and tilted, and each thickness changed, by ±
the amounts you set. Surface form errors can be added too: power and irregularity in fringes (as OpticStudio's TFRN
and TIRR tolerances) and Zernike terms. Each change is ranked by how much it worsens the RMS wavefront, or the MTF at
a frequency you choose. The image can be refocused for every change. Double-click a row to see the MTF for that
change.

![Sensitivity](screenshots/sensitivity.png)

### Filter surface (Ctrl+L)

Finds the best air/glass surface for a dielectric filter coating. This is the surface where the steepest ray meets
the surface at the smallest angle in air, over every field, wavelength and (for a zoom) configuration. Click a row to
see the worst ray on the layout.

![Filter surface](screenshots/filter_surface.png)

The main window then shows the picked surface's worst ray as a dashed line, with its angle:

![The worst ray of the picked surface on the layout](screenshots/filter_surface_layout.png)

### Refocus (Ctrl+F) and Quick refocus (Ctrl+Shift+F)

The **Quick refocus** button on the toolbar finds the best focus with the default settings and applies it straight
away, with no window to fill in. The status bar says what changed. **Analysis ▸ Refocus…** opens the window below,
for other settings, the through-focus curve and **Reset to file focus**.

It finds the best focus for the whole field, like OpticStudio's Quick Focus: the change of one air gap that gives the
best image over every field and wavelength, using the field and wavelength weights in the file.

- **Criterion:** RMS wavefront error, RMS spot radius (about the spot centroid or the chief ray), or the highest MTF
  at a spatial frequency you choose.
- **Focus moves:** the last air space in front of any window, cover glass or filter just before the image, so they
  move with the sensor as in a real focus adjustment. Or the gap just before the image, as OpticStudio does.
- The plot shows the criterion through focus for each field (dashed) and weighted over the field (bold), with the
  current and best focus marked. The table gives each field at both. Double-click a field weight to change it.
- **Apply** moves the focus for this session. Every window then shows the refocused design, and the header says so.
  **Reset to file focus** undoes it. The file is not changed.

![Refocus](screenshots/refocus.png)

### Report (Ctrl+Shift+R)

**Analysis ▸ Report…** writes a PDF of what you tick: the 2D lens layout and the analyses (MTF, relative
illumination, through-focus MTF, field curvature / distortion, OPD fan, chromatic focal shift, PSF, spot diagram),
each with the settings chosen in its own window. For a multi-configuration file you tick the configurations as well.
Each analysis then gets one page with the plot of every configuration on it, and above each plot its EFL, F/#,
entrance pupil diameter, field and image height. Up to six configurations share a page. Every plot is the same size
so you can compare them, and the layouts are drawn at one scale so the moving groups of a zoom show. The first page
lists the first-order values of every configuration.

![A page of a report](screenshots/report.png)

---

## Glass catalogs

The program carries the common glass catalogs: SCHOTT, OHARA, HOYA, CDGM, SUMITA, HIKARI, NHG, CORNING, infrared
materials, plastics and more, about 4,000 materials. Glasses are looked up in the order of the file's catalog list,
as OpticStudio does. The **Materials** tab shows which catalog each glass came from.

### Using your own catalogs, e.g. OpticStudio's

If you have OpticStudio, you can point the viewer at the same catalogs your designs were made with. OpticStudio keeps
them in `Documents\Zemax\Glasscat`, and its Project Preferences ▸ Folders show the exact path.

The simplest way is **File ▸ Use glass catalog folder…** and choose that folder. The viewer remembers it and uses it
every time it starts. **File ▸ Use the default glass catalogs** goes back to the built-in ones.

Or start the viewer with `-g` (or `--glasscat`) and the folder. This overrides the remembered folder for that start:

- **Windows:** make a shortcut to the program (right-click it ▸ **Create shortcut**), open the shortcut's
  **Properties**, and add the folder to the end of **Target**:
  ```
  "C:\Tools\sb_zmx_viewer-windows-x64.exe" -g "C:\Users\you\Documents\Zemax\Glasscat"
  ```
  Start the viewer from that shortcut from then on. The same works from a Command Prompt, and a lens file can follow:
  `sb_zmx_viewer-windows-x64.exe -g "C:\Users\you\Documents\Zemax\Glasscat" "C:\Lenses\mylens.zmx"`.
- **Linux:**
  ```
  ./sb_zmx_viewer-linux-x86_64 -g ~/Zemax/Glasscat
  ./sb_zmx_viewer-linux-x86_64 -g ~/Zemax/Glasscat mylens.zmx
  ```

The folder you give is used instead of the built-in catalogs. The **System** tab shows which folder is in use.

Other ways:

- **A `Glasscat` folder next to the program** is used automatically every time, instead of the built-in set.
- **Drop an `.agf` file** onto the window to add that one catalog.
- **Catalogs inside a `.zar`** archive are used automatically for that design.

The order is: the folder given with `-g`, then the folder remembered from File ▸ Use glass catalog folder…, then a
`Glasscat` folder next to the program, then one in the current folder, then the built-in catalogs. Catalogs inside a
`.zar`, and `.agf` files dropped on the window, come before all of these. The command-line options of the Linux
program, such as `--summary`, do not use the remembered folder, so their results do not depend on an earlier session.
Give `-g` there.

If a design names a catalog the program does not have, the notes say so, and say which catalogs its glasses were
taken from instead. Copies of a glass in different catalogs can differ slightly, so add the original `.agf` if you
have it.

Glass indices follow the system temperature and pressure when the file asks for it, as OpticStudio does.

---

## What it reads

- `.zmx` lens files (old and new OpticStudio and Zemax versions) and `.zar` archives. Units mm, cm, inches and
  metres.
- **Surfaces:** standard, even and odd asphere, extended and extended odd asphere, Q-type asphere, biconic and
  biconic Zernike, polynomial and extended polynomial, superconic, periodic, odd cosine, cubic spline and extended
  cubic spline, Zernike fringe / standard / annular sag, Chebyshev, irregular, grid sag, tilted, toroidal, paraxial
  (ideal) lens and paraxial XY, birefringent in/out.
- **Diffractive surfaces:** every OpticStudio type: binary 1 to 4, diffraction grating, elliptical, toroidal, radial
  and variable line space gratings, hologram 1 and 2, toroidal hologram, optically fabricated hologram, grid phase,
  Zernike fringe / standard / annular phase.
- **Fresnel surfaces:** Fresnel, extended, cylinder and generalized Fresnel.
- **Gradient index:** gradient 1, 2, 3, 4, 5, 7, 9, 10 and 12, and grid gradient.
- **Geometry:** mirrors, coordinate breaks, tilted and decentred surfaces, fold mirrors, prisms, off-axis and
  two-mirror telescopes with obscurations and spiders, tilted object and image planes.
- **Apertures:** floating, circular, rectangular and elliptical apertures and obscurations, spider, and user-defined
  apertures and obscurations, each with its decentre.
- **System:** entrance pupil diameter, image-space F/#, working F/#, float by stop size, object-space NA and cone
  angle; afocal image space; the method to compute F/# (paraxial, or by the exit pupil); ray aiming; vignetting
  factors; solves and pickups; multi-configuration operands (zooms, focus positions, temperature).
- **Non-sequential components inside a sequential design** (polygon-object prisms) are traced.
- **Non-sequential designs** open as a drawing only.

---

## Command line (Linux)

The Linux program also works without its window and prints results to the terminal:

```
./sb_zmx_viewer-linux-x86_64 --summary mylens.zmx                 # EFL, F/#, track, BFL, mass
./sb_zmx_viewer-linux-x86_64 --mtf mylens.zmx --mtf-freqs 10,20,50
./sb_zmx_viewer-linux-x86_64 --ri mylens.zmx                      # relative illumination
./sb_zmx_viewer-linux-x86_64 --field-curvature mylens.zmx         # CSV
./sb_zmx_viewer-linux-x86_64 --opd-fan mylens.zmx                 # CSV
./sb_zmx_viewer-linux-x86_64 --chromatic mylens.zmx               # CSV
./sb_zmx_viewer-linux-x86_64 --sens mylens.zmx                    # sensitivity table
./sb_zmx_viewer-linux-x86_64 --filter mylens.zmx                  # filter surface ranking
./sb_zmx_viewer-linux-x86_64 --image-sim mylens.zmx --sim-out sim.png
./sb_zmx_viewer-linux-x86_64 --report report.pdf mylens.zmx       # the report, every configuration
./sb_zmx_viewer-linux-x86_64 --help                               # every option
```

`--config N` picks a configuration of a multi-configuration file. `-g FOLDER` uses another glass catalog folder, and
`--where-glasscat` prints which folder would be used.

---

## Limitations

This is what the viewer does not do yet. I keep this list up to date with every release.

- **Not modelled:** user-defined (DLL) surfaces and encrypted black boxes. Rays are drawn up to them, the analyses
  are turned off, and the notes say so. Also non-sequential objects other than polygon prisms.
- **Surface types not supported yet:** ABCD, alternate even and odd, atmospheric, conjugate, freeform
  (TrueFreeForm), gradient 6, GRADIUM, Jones matrix, lenslet array, off-axis conic freeform, Q-type freeform, radial
  and toroidal NURBS, retro reflect, slide, zone plate. The notes say so when a file uses one, and the results for
  that design are then not OpticStudio's.
- **Supported in part:**
  - holograms and gratings with a carrier: the focal length, F/# and chromatic focal shift are not the numbers
    OpticStudio lists;
  - gradient 5, 10 and 12 and the grid gradient use one index profile at every wavelength, and their focal length
    can differ from OpticStudio's by up to 0.1 %;
  - aspheres with odd terms at the vertex (a cone on the axis) trace correctly, but their distortion and exit pupil
    can differ.
- **Coatings and polarization** are not applied: no transmission, phase or reflection losses. Relative illumination,
  MTF and PSF are for an uncoated, lossless lens.
- **Not calculated:** physical optics propagation, fibre coupling, optimization and merit functions, and tolerancing
  as OpticStudio does it (the sensitivity table is the viewer's own).
- **Not read:** OpticStudio's session files (the analysis windows saved with a design) and `.IMA` image files.
- **Temperature configurations:** thermally scaled radii and thicknesses (thermal pickups) are worked out again as
  OpticStudio does when it loads the file. A few air spaces still differ from OpticStudio's by up to about ten
  micrometres, and thermally scaled aspheric terms are taken as stored in the file.
- **Relative illumination** behind very small rectangular apertures needs a fine pupil sampling to settle. Raise it
  in the window.
- **Missing glass catalogs:** see [Glass catalogs](#glass-catalogs).
- **If something goes wrong inside a window,** the program carries on and the status bar says "Something went
  wrong" with the error. Use **Update** in that window or reopen it, and please let me know about it.
- The results agree closely with OpticStudio, but I can't guarantee they match in every case. Check anything critical
  in OpticStudio before you rely on it.

---

## Support and terms

If sb_zmx_viewer is useful in your work, please consider supporting its development at
[buymeacoffee.com/shailen001](https://buymeacoffee.com/shailen001) (also under **Help ▸ About**). My other projects
are at [github.com/shailen001](https://github.com/shailen001).

The programs are free of charge and provided as is, without warranty of any kind.

Zemax and OpticStudio are trademarks of Ansys, Inc. sb_zmx_viewer is an independent program. It is not affiliated
with or endorsed by Ansys or Zemax.
