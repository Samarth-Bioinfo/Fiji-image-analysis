# Image Analysis with Fiji: from basics to batch processing


The process starts with the basics (opening images, metadata, filtering, thresholding, measuring) and then works through three analyses on the same set of cell images: counting nuclei, measuring nuclear YAP/TAZ intensity, and calculating a nuclear-to-cytoplasmic ratio for each cell. Every analysis is done by hand first and then automated with a Fiji macro.


---

## Getting started

### Software
1. Download **Fiji** (the *Stable* version) from [fiji.sc](https://fiji.sc).
2. Install it somewhere you have write permission, such as your home folder (`C:\Users\<you>` on Windows, `/Users/<you>` on Mac). If Fiji can't write to its own folder it can't update itself.
3. Open Fiji and let the updater run. If it doesn't start by itself, go to **Help > Update...**.

Parts 3 and 4 also need the **MorphoLibJ** plugin. How to install it is explained at the start of [Part 3](#part-3-measuring-nuclear-yaptaz-intensity).

---

### Data
Download the course data as a ZIP from the (https://github.com/FrancisCrickInstitute/introduction-to-image-analysis-fiji) (green **Code** button > **Download ZIP**). Part 1 uses `Data/Quizzes/` and `Data/demos/`; Parts 2 to 4 use the ten images in `Data/idr0028/`, from IDR study [idr0028](https://idr.openmicroscopy.org/study/idr0028/) (Pascual-Vargas et al., 2017; CC BY 4.0).

---

## Part 1: Introduction to Fiji

### 1.1 Why automate image analysis

Analysing images by hand (drawing around cells, counting by eye, adjusting the threshold until it "looks right") is slow, and it's hard to do the same way every time. Two people, or the same person on two different days, will get different answers from the same image, and nobody can check afterwards exactly what was done.

Automated analysis fixes most of this. Every image is processed with the same steps and parameters, the steps are written down in a script that anyone can rerun, and a hundred images take the same effort as one. That doesn't make the result automatically correct. A script applies a bad threshold just as consistently as a good one, so every automated step still has to be checked by eye on a few images. This is why each analysis below is done by hand first and only then turned into a macro.

### 1.2 Opening images and reading metadata

Microscope images are more than pixels. The file also carries **metadata**: pixel size, objective, exposure time, channel names and acquisition date. Without the pixel size, Fiji can only report measurements in pixels instead of micrometres. Opening files with **Bio-Formats** makes sure Fiji reads this information correctly from proprietary formats such as Zeiss `.czi`.

**Note**: Microscope companies each save images in their own file format (Zeiss .czi, Leica .lif, Nikon .nd2 and many others), and each stores the metadata differently. Bio-Formats reads over 150 of these formats and pulls out the pixel size, channel names and acquisition settings correctly, which is why every image in this guide is opened through File > Import > Bio-Formats rather than File > Open.


**Steps**

1. Go to **File > Import > Bio-Formats**.
2. Select `Data/Quizzes/Quiz_1.czi`.
3. In the **Bio-Formats Import Options** window, set:
   - *View stack with*: **Hyperstack**
   - *Color mode*: **Composite**
   - tick **Autoscale**
   - tick **Display metadata**
4. Click **OK**.


![Bio-Formats import options](images/intro_01_bioformats_dialog.png)
*The Bio-Formats import options window. "Display metadata" opens a table with everything the microscope saved about the image.*

5. A metadata table opens alongside the image. Scroll through it and find the rows for `NominalMagnification`, `LensNA` and `ExposureTime`. Clicking the *Key* column header sorts the rows alphabetically, which makes them easier to find.
6. Click the image window, then go to **Image > Properties...** (`Ctrl+Shift+P`) and look at *Pixel width* and *Unit of length*.



![Image properties](images/intro_03_properties.png)
*Image > Properties shows the pixel size Fiji will use for every measurement: 0.454 µm per pixel for this image.*

**What to notice:** the pixel size came from the file itself, so any area or length you measure on this image is in µm.

### 1.3 Bit depth and saturation

Bit depth sets how many grey levels each pixel can store: 8-bit gives 256 (0 to 255), 16-bit gives 65,536 (0 to 65,535). Many microscope cameras record 12 or 14 bits, which gets saved inside a 16-bit file.

**Steps**

1. Open `Quiz_2_A.czi` and `Quiz_2_B.czi` with **File > Import > Bio-Formats**, using the same settings as in 1.2.
2. Click on each image and look at the title bar. It shows the size and bit depth, for example `2752x2208 pixels; 8-bit`.
3. Check the metadata of both. They are the same sample, imaged with the same 40x objective, 30 seconds apart.
4. With the first channel (DAPI) of each image selected, go to **Analyze > Histogram** and note the min and max values.



**What to notice:**
- If Image was saved as 8-bit, so its intensities were squeezed into 256 levels and information was lost. The two images can't be compared on intensity.
- If other Image's maximum is the top of the 14-bit camera range. Pixels at that value are **saturated**: the true signal could have been higher, but the camera couldn't record it. Saturated pixels make intensity measurements unreliable, so this is **worth checking before quantifying anything.**

### 1.4 What you see vs what is measured

Adjusting brightness and contrast only changes how the image is **displayed**. The pixel values stay the same unless you press **Apply**, and since measurements are made on pixel values, you can adjust the display as much as you like as long as you never press Apply.

**Steps**

1. Open `Data/demos/Low_Contrast_Image.ome.tiff` with Bio-Formats. It looks almost black.
2. Move the mouse over a nucleus and read the **value** in the Fiji status bar (under the toolbar). Note it down.
3. Go to **Image > Adjust > Brightness/Contrast...** (`Ctrl+Shift+C`) and click **Auto**, or drag the *Maximum* slider to the left until the cells are visible.
4. Hover over the same nucleus again. The value hasn't changed.
5. Close the window **without** clicking **Apply**.

**Note**: Pressing Apply would write the adjusted display into the pixel values themselves, and any intensity measured afterwards would no longer reflect the original data. Adjust the display as much as you need to see your cells, but never press Apply on an image you plan to measure. **"So never change original pixel values through this option this is only for visual checking"**

### 1.5 Multichannel images

**Steps**

1. Open `Data/demos/Multichannel_Demos2-5.tif` with Bio-Formats (Color mode: **Composite**).
2. Go to **Image > Color > Channels Tool...** (`Ctrl+Shift+Z`). Tick and untick channels to switch them on and off, and switch between *Composite* and *Grayscale* view.
3. To change a channel's colour, move the **C** slider to that channel and choose **Image > Lookup Tables** (for example *Cyan* or *Magenta*).
4. Go to **Image > Color > Split Channels**. You now get four separate windows called `C1-...`, `C2-...` and so on.
5. Click one of them and go to **Image > Properties...**. Compare the pixel size with the one shown for `Low_Contrast_Image.ome.tiff` in 1.4.
     
<br>

![Channels tool](images/intro_composite.png)
*Composite view with the Channels Tool. Each channel can be switched on and off and given its own colour.*



**Note**: Without channel names in the file, there is no way to tell from the image alone which stain is in which channel, so analysing it means relying on outside information. Here, the channel order comes from the course scripts and the original study (Pascual-Vargas et al., 2017): C1 DNA, C2 α-tubulin, C3 F-actin, C4 YAP/TAZ. In your own work, keep the original microscope files, which store channel names, and record the channel order alongside any exported images.

### 1.6 3D images (optional)

**Steps**

1. Open `Data/demos/3D_Image_Strobl.ome.tiff` with Bio-Formats. The slider at the bottom moves through the 70 z-slices.
2. Go to **Image > Stacks > Z Project...**, choose **Max Intensity** and click **OK**. This makes a single 2D image showing the brightest value along z at each position.
3. Click the original stack again and go to **Image > Stacks > Orthogonal Views** to see side views (XZ and YZ) through the stack.


### 1.7 Filtering to reduce noise

Filters replace each pixel with a value calculated from its neighbours. They're used **before thresholding** to remove noise, so the threshold picks up objects rather than individual noisy pixels.

**Steps**

1. Open `Data/Quizzes/Quiz_4_Filter.tif`. It's covered in black and white specks (salt-and-pepper noise).
2. Make two copies with **Image > Duplicate...** (`Ctrl+Shift+D`), twice.
3. On the first copy: **Process > Filters > Gaussian Blur...**, *Sigma (Radius)* = **2**, then **OK**.
4. On the second copy: **Process > Filters > Median...**, *Radius* = **2**, then **OK**.
5. Put the original and the two filtered copies side by side (**Window > Tile**).

<br>

![Filter comparison](images/intro_filters_comparison.png)
*Original (left), Gaussian blur (middle), median filter (right). The median filter removes the specks and reveals text hidden in the image.*

**What to notice:** the Gaussian blur averages the specks into the surrounding pixels, so the image just becomes blurry. The median filter takes the middle value of the neighbourhood, so isolated extreme pixels are thrown away and edges stay sharp. The right filter depends on the type of noise. Gaussian blur is used in the macros later because ordinary camera noise isn't salt-and-pepper.

### 1.8 Thresholding

Thresholding turns a greyscale image into a binary **mask**: every pixel above a chosen value becomes "object" and everything else becomes "background". It's the simplest way to segment an image, and the choice of threshold directly changes what gets counted.

**Steps**

1. Open `Data/Quizzes/Quiz_3_Threshold.ome.tif`. It contains seven round spots of different brightness.
2. Go to **Image > Adjust > Threshold...** (`Ctrl+Shift+T`).
3. Tick **Dark background**, because the objects are bright on a dark background.
4. Go through the methods in the left drop-down (*Default*, *Otsu*, *Triangle*, *Li*...). The red overlay shows what each one would select. Count how many spots are selected each time.
5. Click **Close** without applying.
6. To compare all methods at once, go to **Image > Adjust > Auto Threshold**, choose method **Try all**, tick **White objects on black background**, and click **OK**.

<br>

![Auto Threshold, try all](images/intro_autothreshold_montage.png)
*Auto Threshold "Try all": the result of every method side by side. Left hand side: original image*

**What to notice:** different methods give different numbers of spots from the same image. An automatic method is reproducible, but it still has to be chosen and checked on your own data.

### 1.9 Measuring objects

**Steps**

1. Open `Data/Quizzes/Quiz_5_Area.ome.tif`. It's a black shape on a white background, already segmented.
2. Check the scale: **Analyze > Set Scale...** should show 1 pixel = 0.212 micron, read from the metadata. Click **Cancel** so nothing changes.
3. Choose what to measure: **Analyze > Set Measurements...**, tick **Area**, **Perimeter**, **Shape descriptors** and **Feret's diameter**, then **OK**.
4. Select the **Wand (tracing) tool** in the toolbar and click inside the black shape. A yellow outline appears around it.
5. **Analyze > Measure** (`Ctrl+M`). A *Results* table opens.

![Set Measurements](images/intro_set_measurements.png)
*Set Measurements decides which columns appear in the Results table.*

<br>

![Results table](images/intro_results_table.png)
*Area is reported in µm² because the file carries its pixel size.*

**What to notice:** the same outline would give a number of pixels instead of µm² if the metadata were missing, which takes us back to 1.2.

### 1.10 Recording a macro

Everything you click in Fiji can be recorded as a line of macro code. This is the easiest way to start writing scripts: do the analysis once by hand with the recorder on, then tidy up the recorded commands.

**Steps**

1. **Plugins > Macros > Record...**. Make sure *Record:* is set to **Macro**.
2. With the recorder open, repeat steps 1.7 and 1.8 on `Quiz_4_Filter.tif` or `Quiz_3_Threshold.ome.tif`. Each command appears in the Recorder as you go, for example:
   ```
   run("Median...", "radius=2");
   setAutoThreshold("Default dark");
   ```
3. Click **Create**. The commands open in the Script Editor, where they can be saved as a `.ijm` file and run again on another image.


<br>

>**About the data used from here on**
>
> - Parts 2 to 4 use ten images from a public dataset in the Image Data Resource, study **idr0028** (Pascual-Vargas et al., 2017). The cells are **triple-negative breast cancer (TNBC) cells**, from the MDA-MB-231 line and its highly metastatic derivative LM2, stained for DNA (C1), α-tubulin (C2), F-actin (C3) and **YAP/TAZ** (C4).
> - **YAP and TAZ** are transcriptional co-activators at the end of the Hippo pathway. In the nucleus they bind TEAD transcription factors and switch on genes for growth, proliferation and migration; when the Hippo pathway is active they are phosphorylated, held in the cytoplasm and degraded. They also respond to the cell's mechanical state: a spread cell with a strong actin cytoskeleton tends to have nuclear YAP/TAZ, a crowded or rounded cell keeps it in the cytoplasm.
> - In normal tissue this acts as a brake that stops cells growing once they are crowded. In many cancers, including TNBC, the brake fails and YAP/TAZ stay nuclear, which drives uncontrolled growth, invasion and metastasis. The original study looked for genes controlling cell shape that switch YAP/TAZ on or off in these cells.
> - The analyses build on each other: **Part 2** counts the nuclei, **Part 3** measures how much YAP/TAZ is in each nucleus, and **Part 4** calculates the nuclear-to-cytoplasmic ratio for each cell. The ratio shows *where* YAP/TAZ is rather than how much a cell has, so it is a readout of whether the YAP/TAZ growth program is switched on, comparable between cells that stain more or less brightly.

<br>

---

## Part 2: Counting nuclei


**Aim:** count the nuclei in each of the ten `idr0028` images, first by hand on one image and then automatically for the whole folder.

**Pipeline:** DNA channel → Gaussian blur → threshold → mask → Analyze Particles → count.

### 2.1 By hand, on one image

1. **File > Import > Bio-Formats** and open `Data/idr0028/003003-10.tif` (Color mode: **Composite**).
2. **Image > Color > Split Channels**. Keep `C1-003003-10.tif` (DNA) and close the other three.

<BR>

![DNA channel](images/count_dapi_raw.png)
*Channel 1: nuclei.*

3. **Process > Filters > Gaussian Blur...**, *Sigma* = **1**, **OK**. This smooths out pixel noise so each nucleus thresholds as one solid object.



4. **Image > Adjust > Threshold...**: method **Default**, tick **Dark background**. Check that the red overlay covers the nuclei and not the background.



5. Click **Apply**. If Fiji asks about conversion, keep the default options. The image becomes a black and white mask.

<BR>

![Mask](images/count_mask.png)
*The binary mask: each white object is one nucleus, or so we hope.*

6. **Analyze > Analyze Particles...**, set:
   - *Size*: `0-Infinity`
   - *Show*: **Outlines**
   - tick **Display results** and **Summarize**
7. Click **OK**.

<BR>

![Outlines](images/count_outlines.png)
*Each detected object is outlined and numbered.*

<BR>

![Summary for one image](images/count_summary_one_image.png)
*The Summary table gives the count, total area, average size and % area. Areas are in pixels because these images have no pixel size.*

**Check the result:** compare the outlines with the original image. Are any touching nuclei counted as one object? Are tiny specks counted as nuclei? (More on this in [Notes and limitations](#notes-and-limitations).)

### 2.2 Automated, for the whole folder: `Counting.ijm`

The macro runs exactly the steps above on every file in a folder.

```javascript
// Open each image with Bio-Formats so the metadata is read correctly
run("Bio-Formats Importer", "open=[" + inputDir + File.separator() + images[i] + "] autoscale color_mode=Composite rois_import=[ROI manager] view=Hyperstack stack_order=XYCZT");
run("Split Channels");
selectImage(1);                              // channel 1 = DNA
run("Gaussian Blur...", "sigma=1");          // step 3
setAutoThreshold("Default dark");            // step 4
setOption("BlackBackground", false);
run("Convert to Mask");                      // step 5
run("Analyze Particles...", "summarize");    // step 6
close("*");
```

**To run it:**
1. **Plugins > Macros > Run...** and select `scripts/Counting.ijm`. You can also drag the file onto Fiji to open it in the Script Editor and click **Run**.
2. When asked, choose the `Data/idr0028` folder.
3. The Log window shows the progress, and a Summary table fills with one row per image.

<br>

![Summary for all images](images/count_summary_all_images.png)
*One row per image: the nuclei count for all ten images in a few seconds.*

> The folder must contain only images. The macro tries to open every file in it, so a stray `.csv` or (on a Mac) a hidden `.DS_Store` file will make it fail.


---

## Part 3: Measuring nuclear YAP/TAZ intensity

**Aim:** measure how much YAP/TAZ signal sits in each nucleus. YAP/TAZ are transcriptional co-activators that move into the nucleus when active, so nuclear intensity is a simple readout of their activity.

**Pipeline:** DNA channel → blur → threshold → label each nucleus → measure YAP/TAZ intensity inside each label.

### 3.1 Install MorphoLibJ

1. **Help > Update...** and wait for the updater to finish checking.
2. Click **Manage Update Sites**.
3. Tick **IJPB-plugins** and close the list.
4. Click **Apply Changes**, then restart Fiji.
5. After restarting there should be a **Plugins > MorphoLibJ** menu.


### 3.2 By hand, on one image

1. **File > Import > Bio-Formats**, open `003003-10.tif`, and this time also tick **Split channels** in the import options.
2. Rename the windows so they're easier to follow: click each one and use **Image > Rename...** to rename C1 to `nuclei` and C4 to `yap_taz`. Close C2 and C3.

<br>

![YAP/TAZ channel](images/yap_channel.png)
*Channel 4, YAP/TAZ. Some cells have a bright nucleus, others have the signal spread through the cytoplasm.*

**Note: Now we using here C1 channel that means only working on nucleus/DAPI image.**

3. Select `nuclei`. **Process > Filters > Gaussian Blur...**, *Sigma* = **2**.
4. **Process > Binary > Options...**, tick **Black background**, **OK**.
5. **Image > Adjust > Threshold...**: method **Otsu**, tick **Dark background**, **Apply**.
6. **Plugins > MorphoLibJ > Binary Images > Connected Components Labeling**, *Connectivity* **4**, *Type* **16 bits**, **OK**. This makes a new image, `nuclei-lbl`, where every nucleus has its own number (1, 2, 3...) as its pixel value.
7. To make the labels visible, **Image > Lookup Tables > glasbey on dark**.

<br>

![Nuclear labels](images/yap_03_nuclei_labels.png)
*Labelled nuclei: each colour is a different object number. A mask only says "nucleus or not"; a label image says "which nucleus".*

**Note: Now calculating the intencity therefore using C4 channel image for YAP/TAZ.**

8. **Plugins > MorphoLibJ > Analyze > Intensity Measurements 2D/3D**:
   - *Input*: **yap_taz**
   - *Labels*: **nuclei-lbl**
   - tick **Mean**, **StdDev**, **Median** and **Number of voxels**
   - **OK**


<br>


![Intensity measurements dialog](images/yap_04_intensity_dialog.png)
*The intensities are read from the YAP/TAZ image, but only inside each nuclear label.*

<br>

![Intensity results](images/yap_05_results.png)
*One row per nucleus: mean, standard deviation and median YAP/TAZ intensity, and nucleus size in pixels.*

<br>

**Note**: In Intensity Measurements (channel C4 YAP) 2D/3D, the *Input* is the C4 (YAP/TAZ) image, where the intensity values come from, and the *Labels* is the `-lbl` image made from C1 (DNA/DAPI image), which marks where each nucleus is. The plugin matches the two pixel by pixel, so for every nucleus in the label image it reads the C4 intensities at the same pixels and gives one row of results per nucleus. Always use the `-lbl` image as Labels, not the mask, because in the mask all nuclei have the same value and can't be told apart.

---

## Part 4: Nuclear-to-cytoplasmic ratio

**Aim:** for every cell, divide the mean YAP/TAZ intensity in the nucleus by the mean intensity in the cytoplasm. A ratio above 1 means YAP/TAZ is mostly nuclear. Unlike raw intensity, the ratio isn't affected by how strongly each cell is stained overall.

**Pipeline:**
1. Segment the nuclei (DNA channel) and label them.
2. Segment the cell area (actin channel).
3. Grow each nuclear label outwards to fill its own cell with a **marker-controlled watershed**, so the cells are separated even where they touch.
4. Cytoplasm = cell minus nucleus.
5. Measure YAP/TAZ in the nucleus and in the cytoplasm, and divide one by the other.

This one has too many steps to do comfortably by hand, so we go straight to the script and keep the intermediate images open to look at.

### 4.1 By hand, on one image

Three channels are used, each with one job:

| Channel | Stain | Job |
|---|---|---|
| **C1** | DNA | Finds the nuclei, and seeds one cell per nucleus |
| **C3** | F-actin | Finds the area covered by cells |
| **C4** | YAP/TAZ | The signal measured. **Never filtered or thresholded** |

**Open and prepare**

1. **File > Import > Bio-Formats**, open `003003-10.tif`, tick **Split channels**.
2. Close **C2**. Rename the others with **Image > Rename...**: **C1 → `nuclei`**, **C3 → `actin`**, **C4 → `yap_taz`**.
3. **Process > Binary > Options...**, tick **Black background**, **OK**.

**Step A: nuclei (C1 only)**

4. Click **`nuclei`**, **Process > Filters > Gaussian Blur...**, *Sigma* = **1**.
5. **Image > Adjust > Threshold...**, method **Default**, tick **Dark background**, **Apply**. `nuclei` is now a mask.
6. **Plugins > MorphoLibJ > Binary Images > Connected Components Labeling**, *Connectivity* **4**, *Type* **16 bits**. This gives **`nuclei-lbl`**: every nucleus has its own number.

**Step B: cell area (C3 only)**

7. Click **`actin`**, **Process > Filters > Gaussian Blur...**, *Sigma* = **1**.
8. **Image > Adjust > Threshold...**, method **Huang**, tick **Dark background**, **Apply**. `actin` is now a mask of everywhere there are cells. Touching cells are still joined together at this point.



**Step C: split the cell area into individual cells**

9. **Plugins > MorphoLibJ > Segmentation > Marker-controlled Watershed**:
   - *Input*: **`actin`**
   - *Marker*: **`nuclei-lbl`**
   - *Mask*: **`actin`**
   - *Compactness*: **0**, tick **Calculate dams** and **Use diagonal connectivity**
   - **OK**
10. Rename the new window **`cells-lbl`** and apply **Image > Lookup Tables > glasbey on dark** to see it.

Each nucleus acts as a seed and grows outwards through the actin mask until it meets the neighbouring cell or the edge of the mask. Every cell ends up with the **same number as its nucleus**, which is what makes the next step work.


**Step D: make the cytoplasm**

11. **Process > Image Calculator...**:
    - *Image1*: **`nuclei-lbl`**
    - *Operation*: **Difference**
    - *Image2*: **`cells-lbl`**
    - tick **Create new window**
    - **OK**
12. Rename the result **`cyto-lbl`**.

Difference calculates |nucleus label − cell label| for every pixel. Inside a nucleus both labels are the same (e.g. 5 − 5 = 0), so the nucleus becomes background. In the cytoplasm the nucleus label is 0, so the result is the cell's own number (|0 − 5| = 5). What's left is a ring of cytoplasm for each cell, carrying the same number as its nucleus.



**Step E: measure YAP/TAZ in both compartments (C4 comes in here)**

13. **Plugins > MorphoLibJ > Analyze > Intensity Measurements 2D/3D**: *Input* **`yap_taz`**, *Labels* **`nuclei-lbl`**, tick **Mean**, **OK**. This gives nuclear YAP/TAZ for each cell. Save the table (**File > Save As...**) as `nuclear.csv`.
14. Run it again: *Input* **`yap_taz`**, *Labels* **`cyto-lbl`**, tick **Mean**, **OK**. This gives cytoplasmic YAP/TAZ for each cell. Save it as `cyto.csv`.

**Step F: calculate the ratio**

15. Open both CSVs in Excel. Each has a **Label** column with the cell number.
16. Match rows **by the Label number**, not by row position, then divide: **Ratio = nuclear Mean ÷ cytoplasmic Mean**.
    - Ratio > 1: YAP/TAZ is mostly **nuclear** (active).
    - Ratio < 1: YAP/TAZ is mostly **cytoplasmic**.

**Check the result**

17. Pick two or three cells, look at them in `yap_taz`, and check that a cell with a visibly bright nucleus has a high ratio and a cell with diffuse signal has a ratio near or below 1.



### 4.1 Prepare the script

1. Drag `scripts/Fluor_Quant.ijm` onto Fiji to open it in the Script Editor.
2. The folders are written into the script, so change them to your own:
   - **line 21** `inputDir = "..."` → the path to your `Data/idr0028` folder
   - **line 24** `outputDir = "..."` → the path to an empty output folder

   Use forward slashes, for example `inputDir = "C:/Users/you/Desktop/Data/idr0028";`

   Alternatively, replace both lines with `inputDir = getDirectory("Select Input Directory");` and `outputDir = getDirectory("Select Output Directory");` so that Fiji asks for the folders each time, as the other scripts do.
3. To see the intermediate images on a single test image, temporarily:
   - change `setBatchMode(true);` to `setBatchMode(false);`
   - put `//` in front of the `close("*");` line near the end of the loop
   - point `inputDir` at a folder holding just one image
4. Click **Run**.

### 4.2 What each step produces

![Actin mask](images/nc_01_actin_mask.png)
*Actin channel after blur and Huang threshold: the area covered by cells.*

![Watershed cells](images/nc_02_watershed_cells.png)
*Marker-controlled watershed: each nucleus grows outwards until it meets its neighbour or the edge of the actin mask, so every cell gets the same number as its nucleus.*

![Cytoplasm labels](images/nc_03_cytoplasm_labels.png)
*Cell labels minus nuclear labels leaves a ring of cytoplasm for each cell.*

![Ratio map](images/nc_04_ratio_map.png)
*Final output: each cell coloured by its nuclear-to-cytoplasmic ratio, with a calibration bar.*

<br>

---
## Writing your own macro

Every script in this repository was built the same way, and you can use the same route for your own analysis:

**1. Record it.** Open **Plugins > Macros > Record...** (*Record:* Macro) and run your analysis once by hand on one image. Every click appears as a line of code. Click **Create** to open it in the Script Editor.

**2. Tidy it.** Delete the lines you don't need (zooming, mistakes, repeated attempts) and add a comment above each step with `//` saying what it does and why.

**3. Replace fixed values with variables.** Put the settings at the top, so they're easy to find and change:
```javascript
sigma = 1;
method = "Default";
run("Gaussian Blur...", "sigma=" + sigma);
setAutoThreshold(method + " dark");
```

**4. Loop over a folder.** Ask for the input and output folders, then repeat the steps for every image:
```javascript
inputDir = getDirectory("Select Input Directory");
outputDir = getDirectory("Select Output Directory");
images = getFileList(inputDir);
setBatchMode(true);                                  // don't draw windows: faster
for (i = 0; i < images.length; i++) {
    if (!endsWith(images[i], ".tif")) continue;      // skip anything that isn't an image
    run("Bio-Formats Importer", "open=[" + inputDir + images[i] + "] autoscale color_mode=Composite view=Hyperstack stack_order=XYCZT");
    // ... your analysis steps ...
    close("*");
}
setBatchMode(false);
```

**5. Make it reusable (optional).** Turn the settings from step 3 into a dialog, so others can change them without editing code, as in `Counting_with_Dialog.ijm`.

**Tips**
- Use `getDirectory()` instead of typing folder paths. Typed paths only work on one computer and are easy to get wrong.
- Keep input and output in **separate folders**. If results are saved next to the images, the next run tries to open the CSVs as images and fails.
- Print the settings you used with `print(...)`, so the Log records how each result was produced.
- Test on a folder with **one image** and `setBatchMode(false)` first, so you can see every intermediate window, before running on everything.
- Save your own version under a new name and keep the original course scripts unchanged.

---

## Troubleshooting

### Images open off-screen, or at a tiny zoom

**What I saw:** after opening an image with Bio-Formats, nothing appeared, or a tiny empty window appeared with a title ending in something like `(1.4%)`. That number is the zoom level: the image was open, but displayed at 1.4% of its size or outside the visible screen. It happened with every image, so the problem was Fiji, not the files.

**Why:** Fiji remembers window positions and calculates window sizes from the screen layout. Working in split-screen, switching monitors or using Windows display scaling (125% or 150%) can leave it with the wrong idea of where the screen is.

**Fixes, quickest first:**
1. **Window > Tile** rearranges all open images across the screen.
2. Click the image window and use **Image > Zoom > View 100%**.
3. **Edit > Options > Appearance...**, tick **Open images at 100%**.
4. On Windows, select the window in the taskbar, press `Alt + Space`, then `M`, and move it with the arrow keys or mouse.
5. **Edit > Options > Reset...** and restart Fiji. This clears saved window positions and usually fixes it for good.
6. If nothing else works, paste one of these into Fiji's Script Editor (**File > New > pates Script (below in box)...**, set **Language > IJ1 Macro**) and click **Run**:

   Move the most recently opened image to the top-left of the screen at a normal size:
   ```javascript
   selectImage(nImages);
   setLocation(50, 50, 900, 700);
   ```


Even when the image isn't visible, menu commands still work on it as long as its window is selected. **Image > Properties** (`Ctrl+Shift+P`) and **Image > Show Info** (`Ctrl+I`) will still show its metadata.

### Other things that caught me out
- **A script fails or gives odd results:** check the input folder contains only images. Results files (CSV) from an earlier run saved in the same folder are the usual cause.
- **Undo doesn't work:** Fiji only remembers the **last** step. If you've drawn on an image with the pencil by mistake, close it without saving and reopen the original. Keep the rectangle tool selected while taking screenshots, since it can't change pixel values.
- **A screenshot shows a small blue rectangle in the corner:** that's Fiji's zoom indicator. Use **Image > Zoom > View 100%** or enlarge the window to remove it.

---

## References

- Barry, D. J., Marcotti, S., Salgueiro Torres, S., Jones, M., & Skórkowska, A. (2025). *Introduction to Image Analysis*. Zenodo. https://doi.org/10.5281/zenodo.16949737
- Pascual-Vargas, P., Cooper, S., Sero, J., Bousgouni, V., Arias-Garcia, M., & Bakal, C. (2017). RNAi screens for Rho GTPase regulators of cell shape and YAP/TAZ localisation in triple negative breast cancer. *Scientific Data*, 4, 170018. https://doi.org/10.1038/sdata.2017.18 (IDR study [idr0028](https://idr.openmicroscopy.org/study/idr0028/))
- Schindelin, J. et al. (2012). Fiji: an open-source platform for biological-image analysis. *Nature Methods*, 9, 676–682. https://doi.org/10.1038/nmeth.2019
- Legland, D., Arganda-Carreras, I., & Andrey, P. (2016). MorphoLibJ: integrated library and plugins for mathematical morphology with ImageJ. *Bioinformatics*, 32, 3532–3534. https://doi.org/10.1093/bioinformatics/btw413
- Schmied, C. et al. (2024). Community-developed checklists for publishing images and image analyses. *Nature Methods*, 21, 170–181. https://doi.org/10.1038/s41592-023-01987-9

---

## Credits

This repository is my write-up of the Introduction to Image Analysis with FIJI workshop I attended at the Francis Crick Institute. The workshop was taught by Sara Salgueiro Torres, Sonia Spitzer and Stefania Marcotti (Francis Crick Institute). The step-by-step walkthroughs, screenshots and notes are mine.


This repository is shared under the same licence as the course material, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

---
