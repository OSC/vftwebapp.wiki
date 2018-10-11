This is a quick summmary of VFT App Slides ([Download](uploads/Set-2-VFT_App-mod.pptx)) from VFT Workshop (03/15/16 - 03/17/16)
#### Step 1 Prepare Environment 
1. Install AweSim Connect ([download](https://github.com/OSC/osc-connect/releases/download/0.97.6689.16821/AweSimConnect.exe)) in local computer
2. Download Input files([download](uploads/VFT_Examples.zip)) to local computer
3. Install vftwebapp([instructions](https://github.com/AweSim-OSC/vftwebapp#development)) in OpenOndemand
4. Open the app
#### Step 2 Upload Input file
1. Click **Add meshes...** button
2. Navigate to input files and open VFT_Examples/lap/lap.inp
3. Click **Start upload** next to Add meshes... button

#### Step 3 Create a new session
1. Click **Open sessions...** button 
2. Click **Add session** button
3. Click **Launch** button
4. Click **Submit** button in the Resolution dialogue
5. Continue next step when status is running

#### Step 4 VFTSolid stage
1. Click Open **VFTSolid** button
2. Wait for vnc window and use VFTSolid for the following steps 
3. Click File->Open->ImportAba
   1. Choose **lap.inp** and click `open` button
4. Click Weld parameters->create->create
5. Click Material Properties->create
    1. Click **Choose Mechanical Property File for Isotropic**
    2. Choose **iso_A508c2_ORNL** from available materials
    3. Click **Create**
6. Click Mesh->BCs->Add by node click and add constraints to the object
   ![constraint](uploads/testcase1.png)
7. Click Weld paramters->Create WP to end run->Full section
    1. Choose **Lap Joint** from Joint Type drop-down list
    2. In highlighted plate thickness section, enter 12.7 in **Plate 1** and **Plate2** fields
    2. Switch from CTSP Inputs tab to **Welding Parameters** tab 
    3. Click **WeldParam1** in the Choose Weld Parameter Set field
    4. Switch from Welding Parameters tab to **Weld Pass Location** tab
    5. Choose **iso_A508c2_ORNL** in the Choose Weld Material Set field
    6. Choose items from **Weld pass/plate location** field and click the corresponding points on the object
    ![items](uploads/testcase3.JPG)
    7. Click **Create** button
8. Export Files
    1. Choose File->Export->CTSP Files
        1. Click **OK** button
        2. Click **Write Files** button
        3. Click **OK** button
        4. Wait for writing files
    2. Choose File->Export->WARP3D Files
        1. Enter **lap** in the WARP3D main file field
        2. Click **Write Files** button
        3. Click **OK** button
        4. Click **Basemetal** from the first column
        5. Click **iso_A508c2_ORNL** from the third
        6. Click **OK** button (Your second column is adjusted automatically by the app)
        7. Click **OK** button
        8. Click **OK** button
        9. Close the window and go back to awesim site
9. Click **Stop** button on Listing Sessions page
10. Click **Confirm**   
#### Step 5 Thermal stage
1. Click **Launch**
2. Click **Submit**
3. Wait for execution
4. Continue next when Stage changes to **structural**
#### Step 6 Structural stage   
1. Click **Launch**
2. Adjust **Restart thermal profile steps** field to 5 (or follow the recommended number below the field)
3. Adjust **Output thermal profile steps** field if it's larger than **Total thermal profile steps** below the field
4. Click **Submit**
5. Wait for execution
#### Step 7 Thermal Paraview
1. Click **Thermal** button in the **results** column
2. Wait for loading
3. Click **Launch with Awesim Connect**
4. Click *Apply* in *Properties*
5. Close the window
#### Step 8 Structural Paraview
1. Click **Structural** button in the **results** column
2. Wait for loading
3. Click **Launch with Awesim Connect**
4. Click **Apply** in *Properties*
5. Close the window 