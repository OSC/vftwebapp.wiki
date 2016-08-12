#Setup weld passes using **VFTSolid**

This tutorial gives you a brief introduction in how to use the feature-filled
**VFTSolid** GUI. This in no way shows you all the options **VFTSolid** has to offer,
but gets your feet wet with a minimalistic walk through on setting up a Tee
weld.

1. Start by creating a working directory if you don't already have one with
   your uploaded files. You will need the Tee mesh file as well as its material
   file.

2. You will then launch the **VFTSolid** GUI by double clicking the **VFTSolid** icon
   on your desktop.

    ![](uploads/tee-vftsolid-00.0.png)

3. You will be presented with the **VFTSolid** GUI.

    ![](uploads/tee-vftsolid-01.0.png)

4. We need to import our mesh into the GUI. Since the provided Tee mesh is in
   an Abaqus format, we will choose *File => Open => ImportAba*.

    ![](uploads/tee-vftsolid-02.0.png)

5. Find the mesh in the working directory you previously created and *Open* it.

    ![](uploads/tee-vftsolid-03.0.png)

6. You will then be able to view your mesh using the mouse to rotate, zoom, and
   translate.

    ![](uploads/tee-vftsolid-04.0.png)

7. We will start by creating constraints (i.e., boundary conditions) on our
   mesh. You can find constraint options under *Mesh => BCs => Add by node
   click*.

    ![](uploads/tee-vftsolid-05.0.png)

8. For our case we will add four constraints to the four bottom corners of our
   Tee weld. The chosen constraints have been outlined in the image below.

    ![](uploads/tee-vftsolid-06.0.png)

    Note: If you have mistakenly clicked the wrong node, you can go to *Mesh =>
    BCs => Remove by click* and click on the incorrectly chosen node to remove
    its constraint.

9. Now we will create a weld parameter group by choosing *Weld => Weld
   parameters => Create*. This allows us to create a named group that controls
   the settings of the welding parameters.

    ![](uploads/tee-vftsolid-07.0.png)

10. The default defined parameters are good enough for now. Click *Create* when
    you are done.

    ![](uploads/tee-vftsolid-08.0.png)

11. In a similar manner as before we will create a material property group by
    choosing *Weld => Material properties => Create*. This allows us to create
    a named group that defines the properties for a given material file.

    ![](uploads/tee-vftsolid-09.0.png)

12. For now we will keep the defaults, but we need to choose our previously
    uploaded material file. Click *Choose Mechanical Property File for
    Isotropic(multi-linear)* and then click *Browse* in the following dialog
    window.

    ![](uploads/tee-vftsolid-10.0.png)

13. Find your material file in the location of your working directory and *Open* it.

    ![](uploads/tee-vftsolid-11.0.png)

14. Then *Create* your new material property set.

    ![](uploads/tee-vftsolid-12.0.png)

15. Before we can specify our weld passes we will need to know the thickness of
    our plates. To do this we can use the *Query => NodalDistance* feature.

    ![](uploads/tee-vftsolid-13.0.png)

16. You will choose a node on one side of the plate followed by clicking a node
    on the opposite side of the plate. The distance between the nodes will be
    given in the red dialog box that appears. For now I have circled the number
    of interest.

    ![](uploads/tee-vftsolid-14.0.png)

17. We repeat the process for the other plate.

    ![](uploads/tee-vftsolid-15.0.png)

18. Now we can begin the process of defining the weld passes. For now we will
    choose an entire element set (marked as the green mesh) to be our weld pass
    by choosing *Weld => Create WP to end run => Full section*.

    Note: If you wanted you could choose part of an element set as a weld pass,
    whether it is a subset of the cross-sectional area or a sub-region along
    the weld direction.

    ![](uploads/tee-vftsolid-16.0.png)

19. The T-Fillet joint type is already selected for us. We will only need to
    set the *Plate Thickness* with the plate thicknesses we calculated
    previously. Fill in both yellow boxes with `25.4`. Then we will click the
    tab labeled *Welding Parameters* for the next step.

    ![](uploads/tee-vftsolid-17.0.png)

20. We select our previously defined weld parameter group *WeldParam1* which
    fills in the yellow boxes below with the weld parameters we specified in
    that named group. Then we click on the tab *Weld Pass Location* for our
    next step.

    ![](uploads/tee-vftsolid-18.0.png)

21. We are now in the *Weld Pass Location* tab.

    1. First we choose our named material property group that we defined previously.
    2. We will want to choose a unique color for this weld pass so click *Change color...*
    3. Pick a unique color in the dialog window that appears.
    4. Click *OK*

    ![](uploads/tee-vftsolid-19.0.png)

22. Confirm the *First item* option is selected. Then click on a face of your
    element set that is chosen perpendicular to the travel of the weld pass.
    The face should change to the color we chose previously.

    ![](uploads/tee-vftsolid-20.0.png)

23. Now we select *Second* from the list shown in the figure below. Then we
    select any face of an element **along** the path we want the weld pass to
    travel. A small blue arrow will appear inside our weld pass pointing in the
    direction of travel for the weld pass.

    ![](uploads/tee-vftsolid-21.0.png)

24. We now choose *Third* from the list. We click on an exposed face of one of
    our plates that is adjacent to the weld pass.

    Note: If we choose the wrong face, just click on the approriate face right
    after the mistake. You will see two green arrows, only the last green arrow
    created will be used.

    ![](uploads/tee-vftsolid-22.0.png)

25. Then we choose *Fourth* from the list. After this we select the exposed
    face of the **other** plate on the far side of the weld pass. Finally we
    click *Create* to create this weld pass.

    ![](uploads/tee-vftsolid-23.0.png)

26. Reorient the image so you get a clear view of the second element set. Then
    choose *Weld => Create WP to end run => Full Section* to begin the creation
    of another full weld pass.

    ![](uploads/tee-vftsolid-24.0.png)

27. We will repeat all the previous steps as before for the first weld pass,
    but this time we will change the cooling time/steps as this is the last
    pass. We want to give the weld sufficient cooling time after the last pass.
    We set *Interpass Cooling Time* to `4500` and *Interpass Cooling Steps* to
    15.

    Then go through the tabs up top defining your weld pass as before. Don't
    forget to choose a different color for this weld pass.

    ![](uploads/tee-vftsolid-25.0.png)

28. Now we want to export our weld passes to the appropriate solvers. First we
    export the CTSP (thermal solver) files by choosing *File => Export => CTSP
    files*.

    ![](uploads/tee-vftsolid-26.0.png)

29. You will be asked to name your files with an appropriate prefix. For now we
    name it `tee`.

    You will also be asked to defined the number of cores. Currently the system
    is limited to `20` cores, but you should set this number to the number of
    weld passes in your simulation up to `20`. In this case we choose `2`
    because we defined 2 weld passes.

    Then we click *OK*.

    ![](uploads/tee-vftsolid-27.0.png)

30. The defaults for the output files are good enough, so we click *Write
    multi_core directories*. Then we click *OK* on the following dialog box.

    ![](uploads/tee-vftsolid-28.0.png)

31. Now we export the WARP3D (structural solver) files.

    ![](uploads/tee-vftsolid-29.0.png)

32. Choose *OK* in the following dialog box.

    ![](uploads/tee-vftsolid-30.0.png)

33. The default filenames are good for our case so we choose *Write files*.
    Then click *OK* in the dialog box that appears.

    ![](uploads/tee-vftsolid-31.0.png)

34. As we only have one material for this problem, in the far most right column choose `material.dat` followed by clicking *OK*.

    Then we click *OK* in the dialog box that appears.

    ![](uploads/tee-vftsolid-32.0.png)

35. Finally, we choose the properties we want to visualize (for now the defaults chosen are good) and click *OK*. Then we click *OK* in the final dialog box.

    ![](uploads/tee-vftsolid-33.0.png)

36. You are now done with the VFTSolid portion of this example and can close down VFTSolid if you wish.

37. We will want to run the thermal solver on this weld next: [Run CTSP](tee-ctsp)
