# MulimgViewer
## 1. Introduction
[MulimgViewer](https://github.com/nachifur/MulimgViewer) is a multi-image viewer that can view multiple images in one interface, which is 
convenient for image comparison, image pair selection, and image stitching.

Features：
* Parallel display of multi-path folders
* Multi-box parallel zoom
* Tap to rotate
* Support remote directory
* Batch resize pictures

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f6.gif)

**Download link**： [Provide Ubuntu and Windows software packages (amd64)](https://github.com/nachifur/MulimgViewer/releases). Other environments can use source code to run. It is recommended to use Python 3.6 or higher.

**Test image folder download link**: https://github.com/nachifur/MulimgViewer/blob/master/img/test_img.zip

Your star is my biggest support for developing and improving this project!

## 2. Python source code operation
After v3.9.1, only Windows-10 package (amd64) will be provided. Other environments can use source code to run. It is recommended to use Python 3.6 or above.
**pip installation:**
```bash
pip install wxpython pillow pytest-shutil
```
**run:**
```python
python3 main.py
```

## 3. Windows-10
Run the exe file directly. You can also download the source code and run `main.py`. 

## 4. Application
### Example 1: Parallel browsing, selection and saving

**Before** you may need to open multiple images, compare them one by one, find the image in the folder, and copy it to another place.

**Now** just use the MulimgViewer, **save the contrast image pair to the local with one click**!

Picture selection uses copy by default, and select `Move file` to cut. Picture selection function: `Parallel auto` or `Parallel manual`, turn off `Parallel+Sequential`.


### Example 2: Parallel zoom

MulimgViewer **supports automatic splicing and saving, and supports parallel zooming**!

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f7.jpg)

At the same time, it supports drawing a box at any position (press and move the left mouse button), and zoom in multiple boxes in parallel (click the right mouse button to generate a new box).

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f11.gif)

Fine-tuning the box: (Note: After opening the `Select box`, you cannot draw a frame by pressing and holding the left mouse button to move)
1. Select `Select box`
2. Click the left mouse button to select the existing magnification box
3. Then use the keyboard up, down, left, and right to fine-tune the magnifying frame
4. Close the `Select box`.

Clear the magnifying box:

method 1:
1. Select `Select box`, keyboard `Del`, delete specific `box`
2. Close `Select box`, keyboard `Del`, delete all `box`

Method 2: 
1. Close `Select box`
2. Double-click the picture with the left mouse button
3. `Ctrl+R` refreshes the display

### Example 3: Dataset browsing, paired data
How long does it take to browse a Dataset of **1,000 images**? Show 100 pictures at a time using MulimgViewer, **just click 10 times** to complete!  MulimgViewer also can conveniently browse and compare paired data.

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f8.jpg)

### Example 4: Support images browsing through remote mounting directory
After mounting the directory of the remote server, select the directory in MulimgViewer to complete the picture browsing. 

For example: use ubuntu's file manager `nautilus`, `stfp://10.8.0.4` to connect to the server.

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f9.jpg)

### Example 5: Support click to rotate

While splicing multiple pictures, click the left mouse button to complete the picture rotation.

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f10.gif)

### Example 6: Batch resize pictures
Using the auto-save function, you can resize pictures in batches. operating:

1. Input mode selection: Sequential, select input folder
2. Select the output directory to save the file
3. Check Auto save all
4. Set Truth resolution to a fixed size, for example: 256,256
5. Click save 💾️

<img width="512" height="512" src="https://github.com/nachifur/MulimgViewer/blob/master/img/f14.jpg"/>

## 5. Instructions

## 5.1 Operation Process
1. Fill in the layout parameters in **Setting**: row (several pictures in a row), num per img (a picture consists of several sub-pictures), col (a column has several pictures)
2. File->Input path, select **input mode**

    2.1. Sequential: Multiple pictures in a folder.

    2.2. Parallel auto: A folder with multiple subfolders. Each subfolders contain multiple pictures.

    2.3. Parallel manual: Manually select multiple folders.
    
    2.4. Image file list: Import image list file from a .txt/.csv file.

3. At this time, the picture is displayed on the panel, you can use **next, previous** to view the next and previous pictures
4. File->Out path, **Select the output path**. The output folder's name is the same as input folder. When conficts occur, it will become the name + number when saving.

## 5.2 Shortcut keys
Enter the path:

    Sequential: Ctrl+E

    Parallel auto: Ctrl+A

    Parallel manual: Ctrl+M
    
    Image file list: Ctrl+F

Output path: Ctrl+O

Next: Ctrl+N

Previous Ctrl+L

Save: Ctrl+S

Refresh: Ctrl+R

Use the up, down, left, and right of the keyboard to move the image in the image panel.

## 5.3 Function introduction

### 5.3.1 Input mode

`Sequential` is a **Serial browsing** mode. There are different pictures with different names in a folder, which are used for splicing pictures.

`Parallel auto` and `Parallel manual` are **Parallel browsing** mode (the names of subfolders are different), you need to ensure that the names of the pictures under each subfolder are the same for different pictures comparison.

`Image File List` is a **custom mode**, importing image lists from txt, csv files. Support csv file multi-line and multi-column display.

If you need automatic arrangement, set `Num per img` to -1.

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f1.jpg)

### 5.3.2 Output mode:

Stitch: Save the stitched image to the *stitch_images* directory

Select: Save the currently browsed images to different folders, the default is copy mode, select `Move file` as cut mode.

Magnifer: Save the magnified image separately to facilitate the user's post-processing.

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f2.jpg)

### 5.3.3 Image Arrangement Automation

Default: `Num per img` = -1, then it is the program **automatic layout mode**. `Num per img` means that several images are combined into one image.

### 5.3.4 Cancel image arrangement automation

When `num per img` = 1 or >1, the image layout is in **manual mode**, then `row` and `col` can be adjusted.

### 5.3.5. Serial display in parallel mode

At this time, you need to select `Parallel+Sequential`, you can display the first n pictures of folders 1-12 at the same time, n can be set by `Num per img`.


### 5.3.6 Auto save

Tick ​​auto save `Auto save all`, click save 💾️

### 5.3.7 Image size normalization

Fill: The image size is the largest size in a group of images, the filling mode (maintain the original pixel resolution)

Crop: Image size is the smallest size in a group of images, crop mode (maintain original pixel resolution)

Resize: The image size is the average size in a group of images, zoom mode (do not maintain the original pixel resolution)

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f3.jpg)


### 5.3.8 Image gap

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f12.jpg)

### 5.3.9 Image Fill

Support multiple color filling. Support background filling **transparent**. **Also support foreground transparency adjustment**.

### 5.3.10 Parallel manual mode supports path import and save

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f4.jpg)

### 5.3.11 Independent display and output size

This function can ensure that the displayed scale is independent of the output.

**Application scenario**:
1. When browsing and displaying 100 images at the same time, the screen can’t fit, just use `Show scale` to zoom
2. The saved pictures caused by 100 stitching are very large, and the file size can be easily controlled by using `Output scale`

### 5.3.12 Parallel zoom
**operating**:

1. Click the zoom in button

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f5.jpg)

2. The mouse changes to a cross cursor and draw a box on the first picture in the upper left corner
3. Select the magnified area: press and hold the left mouse button to select the zoomed area, then release the left mouse button, and the zoomed result will be displayed
4. Add new box: press right mouse button to achieve multi-box zoom

**Tip**:

1. Turn on `🔍️Keep size`, you can get the same zoom result as the original picture's aspect ratio. 
2. `🔍️Scale`, the default is `-1,1`, and the scale is automatically set.
3. You can select `Vertical`, `Crtl+R` to refresh the display, and place the enlarged image on the left side of the original image.
4. `🔍️Scale`, supports custom magnification, the maximum size does not exceed the original image size. For example: `3,3`, zoom in 3 times of length and width.
5. Set `Draw line width` to 0 to hide the box.
6. The unit of `Draw line width` is pixel, and the line width remains unchanged under all zooming. If the width of the displayed box is appropriate when `Show scale` is `0.1,0.1` and `Output scale` is `1,1`, then the width of the output box may be smaller than the image size.

### 5.3.13 Automatic adjustment of window size
Just close `Auto layout`.

### 5.3.14 Browse pictures, precise positioning
Move the slider to realize coarse positioning.
1. `Help`->`Index table`
2. View the picture to display the serial number
3. Enter the serial number and press Enter

![image](https://github.com/nachifur/MulimgViewer/blob/master/img/f13.jpg)

## 6. Attention

### 6.1 Parallel mode

1. Use the multi-image browsing mode (Parallel manual and Parallel auto), and the image names in the compared folders need to be the same!
2. Naming of subfolders. If it is 0,1,2...10,11, it needs to be changed to 00,01,02,...10,11. Because it will become: 0,1,10,11,2...

### 6.2 Multi-image stitching, large pixels, window size issues
1. You can close `Auto layout`, and maximize the window.
2. Adjust the `Show scale`, 0.2, 0.2 zoom out, 2, 2 zoom in.
3. Change `Truth resolution`, resize all photos to the same size, **friendly browsing**.

## 7. License
https://www.gnu.org/licenses/gpl-3.0.en.html

## 8. Future enhancements
Thanks for your comments! You can express your opinions in issues and thank you for adopting them! If you want to cooperate with me in development, please contact me!
- [x] Add precise positioning (currently there is a slider)
- [x] Add image index view to facilitate precise positioning
- [x] Parallel partial zoom function (used for contrast experiment pictures in the paper **needed urgently!**)
- [x] Input method, new: import and storage of path files (@nothingeasy provides suggestions for improvement)
- [x] Add delete function (perfect filter function)
- [x] Save the original framed image (@JuZiSYJ provides suggestions for improvement)
- [x] Each image can be rotated after clicking
- [x] Add multi-box zoom function (@JuZiSYJ provides suggestions for improvement)
- [ ] Add titile for each image (@Faberman provides suggestions for improvement)
- [ ] Comparison of high-definition images, and 1:1 output of enlarged images (@Faberman provides suggestions for improvement)

## 9. Acknowledgements
* nothingeasy: improvement opinions-(input method, new addition: import and storage of path files)
* JuZiSYJ: Suggestions for improvement-(Save original image with frame + parallel zoom)
* Faberman: Suggestions for improvement-(add titile for each image + magnified image  1:1 output) 

## 10. Cite This Project
If you use this project in your research please use the following BibTeX entry.
```
@misc{MulimgViewer2020,
  author =       {Jiawei Liu},
  title =        {{MulimgViewer: A multi-image viewer for image comparison and image stitching}},
  howpublished = {\url{https://github.com/nachifur/MulimgViewer}},
  year =         {2020}
}
```
[![HitCount](http://hits.dwyl.com/nachifur/MulimgViewer.svg)](http://hits.dwyl.com/nachifur/MulimgViewer)