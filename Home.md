# FISH‐ML: Zero Shot Cell Image Segmentation

## Table of Content

1. Installation & Open
2. GUI: Import Images & Select
3. GUI: Generate & Adjust BBOX
4. GUI: Predict & Fine Edit Segmentation
5. GUI: Save & Load Progress
6. GUI: Export to MATLAB

<br>

## Installation & Open

> UCI Ding Lab: FISH-ML is already installed on our desktop, skip the installation part.

### Environment Checklist

- Python 3.11+ (3.11.7 is the development environment)
- Assets folder download [here](google.com). Place under project directory.
- GroundingDino checkpoints and config.

<br>

### Library Checklist

Anaconda or Miniconda is recommended. The `Support & Util` category isn't needed for general user who's not intend to fine tune our model further. 

| GUI        | Core             | Support & Util |
| ---------- | ---------------- | -------------- |
| matplotlib | numpy            | statistics     |
| skimage    | scipy            | transformers   |
| pillow     | torch            | patchify       |
| cv2        | sklearn          | monai          |
| tkinter    | groundingdino    | jupyter        |
|            | segment_anything | tifffile       |

<br>

### Structure

`fishCore.py` - Model loader, predict functions, wrappers

`fishGUI.py` - GUI tool for creating finetune training data

`train_utils/` - Advanced: groundingdino finetune

- `pkl2coco.py` - pickle object to COCO dataset

- `tif2jpg.py` - .tif HDR greyscale image to RGB .jpg

`sam_train/` - Advanced: segment anything finetune

- `dataset_prep.py` - MATLAB .mat to dataset object

- `dataset_proc.py` - training class (pre-train)

- `fishLoader.py` - general MATLAB related functions

- `train.py` - training process

`assets/` - data, demoTifs, icon, img, model, tif folder

`archive/` - Advanced: notes and development progresses

<br>

### Usage

#### GUI

> UCI Ding Lab: config.ini edited.

Edit `config.ini`, make sure `config` and `wrights` path under `[dino]` is correct. Also make sure `icon_folder` under `[gui]` is correct.

Open CMD (Windows) / Terminal (Mac):

```
python3 fishGUI.py
```

<br>

#### Pipeline

Coming soon...

<br>

<a href="https://ibb.co/RB1RHY2"><img src="https://i.ibb.co/dLS8KjB/select.png" alt="select" border="0"></a>

## GUI: Import Images & Select

### Import by Folder

1. Place `.tif` images inside folder
2. Click on import button, select the target folder
3. Images appear on scrollbar.

<br>

### View & Select

Select mode can help our user select out useless images. These images will not be saved and export to pickle file / MATLAB .mat / dataset .arrow files.

1. Click on any image on scrollbar to present it on the canvas.
2. `Select` button is in toggle switch style, will enter select mode when switch on.
3. All images are selected by default. Click on any image on scrollbar to discard it, which indicate by a red cross.
4. Toggle the `Select` button again to confirm. Note: Abandoned images will not ever show on the GUI again. This operation will not delete the original .tif file.

<br>

<a href="https://ibb.co/qMw73f6"><img src="https://i.ibb.co/gMCmLpY/bbox.png" alt="bbox" border="0"></a>

## GUI: Generate & Adjust BBOX

### Grounding Dino Generation

Model begins its calculation right after any import. A image had BBOX successfully generated will have a blue dot indicator on the top right corner of abstract. `BBOX` button is also a toggle switch for BBOX mode, where you can add, remove, free form bonding box.

<br>

### Create, Del, Edit BBOX

1. Click on any BBOX to edit, border will turn orange upon selected.
2. There are four anchor for triangular free form, and one anchor on the bottom for shifting, drag to edit.
3. `Backspace <-` is the shortcut for delete, and the add new box button is located in the tool bank on the right.
4. Toggle `BBOX` button again to save any BBOX changes.

<br>

<a href="https://ibb.co/jfKXtSd"><img src="https://i.ibb.co/KhZvnJY/segment.png" alt="segment" border="0"></a>

## GUI: Predict & Fine Edit Segmentation

### SAM

Once `Segmentation` button is toggled and the program enters segmentation mode, our finetuned SAM model starts running foreground and gives segmentation. GUI is designed in lazy mode due to the latency of prediction. A orange button will appear under the blue indicator for BBOX if a segmentation had been generated.

<br>

### Fine Edit

1. Click on any cell segment area to start. Segment is selected when it turned cyan.
2. `Brush` can add area, `Eraser` can remove area, both need to performed on selected segment.
3. Click on background or any other cell to de-select.
4. Adject pen size on the slide bar in the tool bank on the right side.

<br>

<a href="https://ibb.co/WHN16DV"><img src="https://i.ibb.co/D1PntGr/save.png" alt="save" border="0"></a>

## GUI: Save & Load Progress

### SL

> UCI Ding Lab: Save function is for our training, .pkl files will be unpacked and used as our new datasets. Please ensure the accuracy on the uploaded ones that puts in actually use, otherwise it can be a good feature for software failure backup and progress saving.

`Save Progress`  and `Load Progress` button are located on the top right corner. A pop up window would prompt you to give a file name for the `.pkl` file. This pickle file will save any progress you made include selection, BBOX changes, segment changes, etc...

<br>

### Advanced: Format

`bundle` object is used to pack and unpack our abstract pool. If no BBOX or segmentation generated, a empty list will be stored. No image raw data will be included, only the path.

<br>

## GUI: Export to MATLAB

**For UCI Ding Lab users only**, the export button on the right bottom corner will grab everything into a `.mat` file that has the same format as our training data file.