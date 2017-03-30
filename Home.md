# Documentation

### Requirements

Required:

- Windows XP, 7, 8, 10
- [AweSim Connect](https://apps.awesim.org/assets/wiag/connect/latest/AweSimConnect.exe) v0.90+

Optional:

- [VFTSolid v1.3.1](uploads/VFTSolid_v1.3.1.zip) Win32 (Dec. 30, 2016)
- [VFTSolid v1.3.0](uploads/VFTSolid_v1.3.0.zip) Win32 (Dec. 22, 2016)
- [VFTSolid v1.2.20](uploads/VFTSolid_v1.2.20.zip) Win32 (Nov. 21, 2016)
- [VFTSolid v1.2.19](uploads/VFTSolid_v1.2.19.zip) Win32 (Nov. 8, 2016)
- [VFTSolid v1.2.18](uploads/VFTSolid_v1.2.18.zip) Win32 (Nov. 7, 2016)
- [VFTSolid v1.2.17](uploads/VFTSolid_v1.2.17.zip) Win32 (Nov. 7, 2016)

### Final Report, Tutorial, and VFT/AweSim Manual

[Download the Document](#)

### AweSim Connect Setup

These instructions will get a new user setup with AweSim Connect. You only need
to do this if you don't already have AweSim Connect.

1. Download and save [AweSim Connect](https://apps.awesim.org/assets/wiag/connect/latest/AweSimConnect.exe) somewhere on your local machine (e.g., on your `Desktop` or `My Documents`)
2. Open AweSim Connect from the saved location.
3. Type in your **AweSim** `username` and `password`.
4. Click the check box `Remember me`.
5. You can now close AweSim Connect and begin using the browser VFT Sim app. When you click appropriate links in the web app it should in turn open AweSim Connect for you.

### VFT Workshop (03/15/16 - 03/17/16)

The following powerpoint slides were given during the Spring 2016 VFT workshop
hosted at the [Ohio Supercomputer Center](https://www.osc.edu). You can find the example input meshes
in the below Examples section.

- Workshop Agenda ([Download](uploads/VFT_Training_Syllabus.docx))
- Workshop Presentations
    1. VFT Short Summary ([Download](uploads/Set-1-VFT_Short_Summary.pptx))
    2. VFT App 1/2 ([Download](uploads/Set-2-VFT_App.pptx))
    3. VFT App 2/2 ([Download](uploads/Set-2-VFT_App-mod.pptx))
    4. Intro to OSC HPC ([Download](uploads/Set-3-intro-to-osc-hpc-and-supercomputing.pptx))
    5. VFT Files ([Download](uploads/Set-4-VFT_files.pptx))
    6. VFT WARPD3D Solutions ([Download](uploads/Set-5-VFT_WARP3D_Solution_Description.pptx))
- VFT Poster ([Download](uploads/VFT-OSCposter.pptx))

### Examples

Here you can find a multitude of example meshes. Some examples include
constraint files as well as restart files.

| Example            | Files                                                                                                                                                                                                                                                              | Walkthrough                      |
| -------            | -----                                                                                                                                                                                                                                                              | -----------                      |
| bop                | [bop.inp](uploads/bop.inp)                                                                                                                                                                                                                                         |                                  |
| boss               | [boss.inp](uploads/boss.inp)<br/>[boss.constraints](uploads/boss.constraints)                                                                                                                                                                                      |                                  |
| bracket 4welds     | [bracket-4welds.inp](uploads/bracket-4welds.inp)                                                                                                                                                                                                                   |                                  |
| bracket 6welds     | [bracket-6pass.inp](uploads/bracket-6pass.inp)                                                                                                                                                                                                                     |                                  |
| bracket continuous | [bracket.inp](uploads/bracket.inp)<br />[bracket-cont.constraints](uploads/bracket-cont.constraints)                                                                                                                                                               |                                  |
| butt weld thick    | [butt.inp](uploads/butt.inp)<br />[butt.constraints](uploads/butt.constraints)                                                                                                                                                                                     |                                  |
| cradle             | [cradle.inp](uploads/cradle.inp)                                                                                                                                                                                                                                   |                                  |
| frame              | [four_corners.inp](uploads/four_corners.inp)<br />[four_corners.msh](uploads/four_corners.msh)<br />[four_corners.VFTr](uploads/four_corners.VFTr)                                                                                                                 |                                  |
| lap                | [lap.inp](uploads/lap.inp)<br />[lap.constraints](uploads/lap.constraints)                                                                                                                                                                                         |                                  |
| pipe               | [pipe.inp](uploads/pipe.inp)<br />[edbud_bc.inp](uploads/edbud_bc.inp)                                                                                                                                                                                             |                                  |
| rr8                | [rr8-1_bc.inp](uploads/rr8-1_bc.inp)<br />[plate_complex.inp](uploads/plate_complex.inp)                                                                                                                                                                           |                                  |
| sae                | [sae.inp](uploads/sae.inp)<br />[material650.dat](uploads/material650.dat)                                                                                                                                                                                         |                                  |
| submarine          | [sub-femap.inp](uploads/sub-femap.inp)                                                                                                                                                                                                                             |                                  |
| tee2               | [Tee2.inp](uploads/Tee2.inp)<br />[tee2-res-step34.wrp](uploads/tee2-res-step34.wrp)<br />[tee2-res-step34_flat.text](uploads/tee2-res-step34_flat.text)<br />[compute_commands_all_profiles-res-step34.inp](uploads/compute_commands_all_profiles-res-step34.inp) | [Tee2 Walkthrough](tee-vftsolid) |
| thick plate        | [thickplate.inp](uploads/thickplate.inp)                                                                                                                                                                                                                           |                                  |
| nozzle             | [nar_gap_nozzle.inp](uploads/nar_gap_nozzle.inp)                                                                                                                                                                                                                   |                                  |

### Manuals

Here you can find an array of manuals and documentation on the various VFT
workflow components.

- DOE Phase I SBIR Final Proposal ([Download](uploads/DOE_Phase_I_SBIR_Final.pdf))
- VFT Simulations in WARP3D Presentation ([Download](uploads/VFT_update_Aug_4_2015.pptx))
- CTSP User Manual ([Download](uploads/CTSP-SOLID.doc))
- CTSP Publication ([Download](uploads/CTSP-WeldingJournal.doc))
- UMAT User Manual ([Download](uploads/umat35-weld.doc))
- Paraview Guide ([Download](http://www.paraview.org/paraview-downloads/download.php?submit=Download&version=v5.0&type=data&os=all&downloadFile=ParaViewGuide-CE-v5.0.0.pdf))

### VFT References

- [VFT WRS References](uploads/Selected-VFT-WRS-paper-References.docx)
- [VFT WRS Theory References](uploads/Selected-VFT-WRS-Theory-paper-References.docx)
- [VFT WRS Validation References](uploads/Selected-VFT-WRS-Validation-paper-References.docx)
- [VFT WRS Crack Growth References](uploads/Selected-VFT-WRS-Crack-Growth-paper-References.docx)
