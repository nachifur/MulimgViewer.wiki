# Mulimg viewer
## 1. Introduction
[Mulimg_viewer](https://github.com/nachifur/Mulimg_viewer) is a multi-image browser that can view multiple images in one interface, which is convenient for image comparison, image pair selection, and image stitching.
## Installation guide 
[Provide Ubuntu and Windows software packages (amd64)](https://github.com/nachifur/Mulimg_viewer/releases). Other environments can use source code to run. It is recommended to use Python 3.6 or higher.

[Test image folder download link](https://github.com/nachifur/Mulimg_viewer/blob/master/img/test_img.zip)

## 2. Ubuntu
It is recommended to use conda installation, `pip install wxpython` may fail.
### 2.1 Install and run using source code
#### Install
```bash
sudo apt-get install build-essential libgtk-3-dev
/usr/bin/pip3 install wxpython pillow pytest-shutil
```
#### Run
```python
python3 main.py
```
Notes: Failed to open file “/home/liu/.local/share/recently-used.xbel

Solution: 
```bash
sudo chmod 777 * -R /home/liu/.local/share
```
### 2.2 Install and run using deb package
[The deb package has been released](https://github.com/nachifur/Mulimg_viewer/releases) and has been tested on Ubuntu 18.04 (amd64).
#### Install
```bash
sudo dpkg -i xxx.deb
```
#### Run
```bash
/etc/Mulimg_viewer/main

```
## 3. window
An exe file has been packaged and tested under win10. You can also download the source code and run `main.py`.

## 4. Application
### Example 1:

In deep learning, you may encounter the following problem: When comparing one or more models, multiple output folders are generated. If you judge which model is the best through certain indicators, you need to **select** the corresponding **image pair** to compare the experimental results.

**Previously**, you might need to open multiple images, compare them one by one, find the image in a folder, and copy it to another location.

**Now**, just use the Mulimg_viewer multi-image browser, enter each directory you want to compare, and then save the comparison image pair locally with one click!

### Example 2:

Mulimg_viewer can easily complete vertical and horizontal stitching, supports **automatic stitching and saving**.
![software interface](https://github.com/nachifur/Mulimg_viewer/blob/master/img/f0.jpg)


## 5. Instructions

## 5.1 Operation Process
1. Fill in the layout parameters in **Setting**: row (several pictures in a row), num per img (a picture consists of several sub-pictures), col (a column has several pictures)
2. File->Input path, select **input mode** (3 types)

    2.1. Sequential: Multiple pictures in a folder.

    2.2. Parallel auto: A folder with multiple subfolders. There are n subfolders under a folder, and there are pictures in the subfolders.

    2.3. Parallel manual: Manually select multiple subfolders.

3. At this time, the picture is displayed on the panel, you can use **next, last** to view the next and previous pictures
4. File->Out path, **Select the output path**. The output folder name is the input subfolder name. When the name of the subfolder is the same, it becomes the name + number when saving.

## 5.2 Shortcut keys
Enter the path:

    Sequential: Ctrl+E

    Parallel auto: Ctrl+A

    Parallel manual: Ctrl+M

Output path: Ctrl+O

Next: Ctrl+N

Previous Ctrl+L

Save: Ctrl+S

Refresh: Ctrl+R

Use the up, down, left, and right of the keyboard to move the image in the image panel.

## 5.3 Function introduction

### 5.3.1 Input mode

1 is the **Serial View** mode. There are different pictures in a folder with different names, which are used to stitch these pictures.

2 and 3 are in the **Parallel View** mode, you need to ensure that the pictures under each subfolder have the same name for comparison of different pictures.

![image](https://github.com/nachifur/Mulimg_viewer/blob/master/img/f1.jpg)

### 5.3.2 Output mode:

Stitch: Used when **image stitching**, save the stitched image to the *stitch_images* directory

select: Used in **image selection**, save the currently browsed images to different folders

Both: Save at the same time

![image](https://github.com/nachifur/Mulimg_viewer/blob/master/img/f2.jpg)

### 5.3.3 Image Arrangement Automation

Default: num per img = -1, then it is the program **automatic layout mode**. num per img means that several images are combined into one image.

### 5.3.4 Cancel image arrangement automation
When num per img = 1 or >1, the image layout is in **manual mode**, at this time row and col can be adjusted.

### 5.3.5 Auto save

Tick ​​auto save, click save 💾️

### 5.3.6 Image size normalization

Fill: The image size is the largest size in a group of images, the filling mode

Crop: Image size is the smallest size in a group of images, crop mode

Resize: The image size is the average size in a group of images, zoom mode

![image](https://github.com/nachifur/Mulimg_viewer/blob/master/img/f3.jpg)

### 5.3.7 Image interval

The gap value can control the spacing in the x and y directions. You can use a **negative number**, and then you can achieve the effect of **covering overlap**.

### 5.3.8 Image Fill

Support multiple color filling. Support background filling **transparent**. **Also support foreground transparency adjustment**.

## 6. Attention

1. Use the multi-image browsing mode (input paths are modes 1 and 2), and the image names in the compared folders need to be the same!
2. Naming of subfolders. If it is 0,1,2...10,11, it needs to be changed to 00,01,02,...10,11. Because it will become: 0,1,10,11,2...

## 7. License
https://www.gnu.org/licenses/gpl-3.0.en.html

## 8. Future enhancements
Thanks for your comments! You can express your opinions in issues and thank you for adopting them! If you want to cooperate with me in development, please contact me!
- [x] Add precise positioning (currently there is a slider)
- [x] Add image index view to facilitate precise positioning
- [ ] Parallel partial zoom function (used for contrast experiment pictures in the paper **needed urgently!**)
- [ ] Input method, new: import and storage of path files (@nothingeasy provides suggestions for improvement)
- [ ] Add delete function (perfect filter function)
- [ ] Multi-template puzzles with any number of images, each image can be rotated and translated after clicking
- [ ] Used for image classification and annotation?
## 9. Acknowledgements
nothingeasy: improvement opinions-(input method, new addition: import and storage of path files)
## 10. Cite This Project
If you use this project in your research please use the following BibTeX entry.
```
@misc{Mulimgviewer2020,
  author =       {Jiawei Liu},
  title =        {{Mulimg viewer: A multi-image viewer for image comparison and image stitching}},
  howpublished = {\url{https://github.com/nachifur/Mulimg_viewer}},
  year =         {2020}
}
```