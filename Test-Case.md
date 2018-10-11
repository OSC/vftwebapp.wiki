#### Step 1 Prepare Environment 
1. Install [AweSim Connect](https://github.com/OSC/osc-connect/releases/download/0.97.6689.16821/AweSimConnect.exe)
2. Install [vftwebapp](https://github.com/AweSim-OSC/vftwebapp#development)
3. Download Input files([VFT_Examples.zip](uploads/VFT_Examples.zip)) to local computer

#### Step 2 Upload Input file
1. Click `Add meshes...` button
2. Open VFT_Examples/lap/lap.inp
3. Click `Start upload` next to `Add meshes...` button

#### Step 3 Create a new session
1. Click `Open sessions...` button 
2. Click `Add session` button
3. Click `Launch` button
4. Click `Submit` button in the Resolution dialogue
5. Wait for status becoming `running`

#### Step 4 VFTSolid stage
1. Click Open `VFTSolid` button
2. Wait for vnc window pop up
3. Click File->Open->ImportAba
   1. Choose `lap.inp` and click `open` button
4. Click Weld parameters->create->create
5. Click Material Properties->create
    1. Click Choose `Mechanical Property File for Isotropic`
    2. Choose one from available materials
    3. Click `Create`
6. Click Mesh->BCs->Add by node click
![constraint](uploads/testcase1.png)
