<p align="center">
<a href="https://github.com/nachifur/MulimgViewer" target="_blank">
<img width="251" height="251" img align="center" alt="multiple images viewer" src="https://user-images.githubusercontent.com/32936898/224470786-d7c590e6-8a0e-4d0e-b897-50906e5eb209.png" />
</a>
</p>

<p align="center">
<a href="https://github.com/nachifur/MulimgViewer/stargazers" target="_blank">
 <img alt="GitHub stars" src="https://img.shields.io/github/stars/nachifur/MulimgViewer.svg" />
</a>
<a href="https://github.com/nachifur/MulimgViewer/releases" target="_blank">
 <img alt="All releases" src="https://img.shields.io/github/downloads/nachifur/MulimgViewer/total.svg" />
</a>
<a href="https://www.oscs1024.com/project/oscs/nachifur/MulimgViewer?ref=badge_small" alt="OSCS Status"><img src="https://www.oscs1024.com/platform/badge/nachifur/MulimgViewer.svg?size=small"/></a>
</p>

# MulimgViewer
## 1. Introduction
[MulimgViewer](https://github.com/nachifur/MulimgViewer) is an image viewer, which is capable of displaying multiple images in one window. It is very useful for image comparison, selection and stitching.

Features:
* Loading images from multiple folders and displaying them side by side
* Simultaneous magnification of multiple selected areas
* Image rotation
* Remote directory support
* Bulk image resizing

![f6](https://user-images.githubusercontent.com/32936898/224470721-c49f0269-70ad-419d-bbd0-f2a8eaa7a453.gif)

**Download link**: [Windows 10 binary package (amd64)](https://github.com/nachifur/MulimgViewer/releases)

[**Quick start**](#5.2)

Your star is my biggest support in developing and improving this project!

## 2. Python source code usage (windows\linux\ios)
After v3.9.1 only Windows 10 binary package (amd64) will be provided. But you can still use the source code to run the tool on other platforms. It is recommended to use Python 3.6 or newer.

**pip installation:** (If there is an error in the installation process, you can use conda.)
```bash
pip install wxpython pillow pytest-shutil numpy requests piexif
```
**run:**
```python
python3 MulimgViewer.py
```

## 3. Windows 10
Execute the provided binary file directly. Or download the source code and run `MulimgViewer.py`. 

After v3.9.3, Windows 10 provides installation version `_Setup.exe` and portable version `_Portable.exe` (installation version `_Setup.exe` starts faster).

## 4. Application Scenarios

### Example 1: Parallel image browsing
How long does it take to browse a dataset - CelebA of 202,599 images? Display 1000 images at once using MulimgViewer — you will be all set in 200 clicks! [See details.](#5.2)

![f15](https://user-images.githubusercontent.com/32936898/224470768-96eb5aee-8ca0-4903-ab80-d624b7aee691.jpg)

### Example 2: Parallel image selection and saving

**Previously**, you had to open each image separately, compare them one by one, then find the specific images in a folder and copy them to another place.

**Now** you can use MulimgViewer to load and display all the images from multiple directories at once, then **export the image pairs with one click**!

![Parallel_select](https://user-images.githubusercontent.com/32936898/224470788-799e5141-a8a0-4e4b-b58b-cd61f5446591.jpg)

In `Select` output mode images will be copied by default, and moved if `MoveFile` option is selected. Use `Select` output mode with `Parallel Auto` or `Parallel Manual` input modes and disabled `Parallel+Sequential` option.

### Example 3: Parallel zoom

MulimgViewer **supports automatic image stitching, saving and magnification in parallel**!

![f7](https://user-images.githubusercontent.com/32936898/224470740-375f42ee-a9d3-4902-b9d4-9945bc84044c.jpg)

You can select any part of the image to magnify that area. Click `Zoom 🔍`, then click the left mouse button and draw a rectangle. Also you can duplicate the selection (click the right mouse button) and view all magnified areas simultaneously. [See details.](#5.4.12)

![f11](https://user-images.githubusercontent.com/32936898/224470749-46b0507d-b1c8-4418-9429-6874579ffdca.gif)

### Example 4: Dataset browsing, paired images
MulimgViewer makes it easy to view and compare paired images.

![f8](https://user-images.githubusercontent.com/32936898/224470741-b6466206-6397-4383-a56c-92c601128170.jpg)

### Example 5: One-click generation of paper comparison chart
Support to display the title and adjust the box position. When the box position is `middle bottom`, it is recommended to `🔍️Scale=-1,-1`; if you choose other positions mode, adjust `🔍️Scale` by yourself, for example: `🔍️Scale=1.5,1.5`. [See details](#5.4.14)

![f17](https://user-images.githubusercontent.com/32936898/224470773-0917564d-e74c-4f3e-9434-f3cb7d7687de.jpg)

Show the half of an image. Check `OneImg`. When `NumPerimg=2`, combine two images into one image. When `Gap(x,y)=*,*,0,*,*`, the gap is eliminated.

![f18](https://user-images.githubusercontent.com/32936898/224470775-aa84975a-29e4-4d6a-b826-7ffbb4cbbbc6.jpg)

### Example 6: Browse images in a remote directory
After mounting a remote directory you can open that directory in MulimgViewer to view the images. 

1. Ubuntu: In the example below we connected to server `stfp://10.8.0.4` using Ubuntu's file manager `nautilus`.

<img width="500" height="200" src="https://user-images.githubusercontent.com/32936898/224470743-2c3b25e2-9835-4324-812d-17d6088abdc0.jpg"/>

2. win10: After installing WinFsp and [SSHFS-Win](https://github.com/billziss-gh/sshfs-win), fill in the remote server ip in the file explorer, for example: `\\sshfs\user@ip!port`

<img width="500" height="200" src="https://user-images.githubusercontent.com/32936898/224470772-7282bfaf-702c-4f95-a388-8d9db4f51e39.jpg"/>

### Example 7: Click to rotate

Click `Rotate ↷`, then click the left mouse button to rotate an image.

![f10](https://user-images.githubusercontent.com/32936898/224470746-39609e38-b610-4254-baf5-3ad4385f9171.gif)

### Example 8: Batch image resizing
It is possible to batch resize images using the auto-save function. Step-by-step instructions:

1. Input mode: `Sequential`. Choose the input directory;
2. Choose the output directory;
3. Check `AutoSaveAll`;
4. Set `TruthResolution` to a fixed size, for example `256,256`;
5. Click `Save 💾️`.
