# Pattaya Site 1 ground surface: SketchUp vs GeoSection page 1 (21 Dec 2026)

Same profile (Prospect Site 1, profile 1): 0,0 / 1.5,0 / 4.48,-4.142 / 8.476,-4.779 / 15.557,-7.25 / 18.588,-9.0, revolved about the toe B, +-17.7238 deg (analytic area 129.885 m2, BOQWorks 129.873 m2).

| Step | SketchUp 2023 (real mouse/keys, harness pyautogui) | GeoSection page 1 (scripted Tk events, NOT a real mouse) | Same tool? |
|---|---|---|---|
| Draw profile | Line, first click then typed [x,y,z] per vertex | Line, typed "x y z" per vertex | YES |
| Close profile to a face | closed with 2 extra edges -> Face made automatically | not needed (no faces in GeoSection) | NO FACE OBJECT |
| Select | window select (edges separately) | click on the line (whole polyline) | YES (simpler) |
| Rotate -17.7238 deg about the toe | Rotate, centre click, reference click, typed angle | Rotate, centre click, reference click, typed angle | YES; vertices identical to 4 decimals (A' = 0.8823, 5.6587) |
| Sweep 35.4477 deg | Arc (centre) + Follow Me | Rotate-copy 35.4477/12 deg with array "12x" (13 profiles) | Follow Me MISSING; Arc by centre MISSING (only 2-point arc) |
| Surface | solid with 12 sweep steps | "สร้างผิวจากจุดและเส้น" (TIN) | YES |
| Surface area | 129.389 m2 (-0.38 %) | 129.840 m2 exact TIN (-0.035 %), 129.69 m2 on the display grid | - |
| Height check | - | 400 random points vs the analytic revolved profile: max |dz| 0.0077 m, rms 0.0022 m | - |

Findings
1. The surface CAN be drawn in GeoSection with SketchUp's own tools (Line, Select, Rotate, Rotate-copy array) and gives a closer result than SketchUp's Follow Me (SketchUp loses ~0.7 deg at each end because the 12-chord arc is mitred).
2. Missing tools versus SketchUp for this job: Follow Me (sweep a profile along a path), Arc by centre/start/angle (and Pie), and faces (closed profile -> face, push/pull a face).
3. Things that surprised: (a) clicking near a vertex with Select picks the vertex, not the line - rotating it then moved ONE vertex and bent the profile silently (found in the first run); (b) TIN over bare line vertices is ill-conditioned for rays this thin (Delaunay of the 66 vertices alone gave 153-167 m2 depending on float noise); GeoSection is safe only because it adds points along each line every `cell`; (c) the surface is the convex hull only.
4. Not verified: real mouse in GeoSection; SketchUp area uses its own faceted arc (12 segments, default) - more segments would close the gap; GeoSection result is the geometry of an ASSUMED ground (no survey).

Files: Pattaya_ground_surface_SU_reference.skp, su_result.json, geosection_result.json, page1_vs_sketchup.py (gui/), screenshots in this folder and gs_run/.
