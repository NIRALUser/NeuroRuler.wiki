# DEPRECATED, OLD. Moved to homepage

Here are some quick summaries of our project's dependencies. Also see [Platform Selection](https://tarheels.live/comp523teamd/platform-selection/).

# `PyQt`

- GUI

## How to use

- Download [QtDesigner](https://build-system.fman.io/qt-designer-download).
- [YouTube video](https://www.youtube.com/watch?v=MOItX2aKTGc)
  - He imports QtDesigner's `.ui` file and codes the rest.
- [YouTube playlist](https://www.youtube.com/watch?v=Vde5SH8e1OQ&list=PLzMcBGfZo4-lB8MZfHPLTEHO9zJDDLpYj)
  - He exports QtDesigner's Python code and codes starting from the raw Python code. I think this is a worse approach. But the videos are otherwise great.
- [Multiple screens](https://www.youtube.com/watch?v=82v2ZR-g6wY)
- There are [errors](https://stackoverflow.com/questions/69870103/how-to-fix-pyqt6-tools-installation-error) when installing `pyqt-tools` on Python 3.10. Reverting to Python 3.9 could fix it. But it also seems like we might not need `pyqt-tools`.
- [No major differences](https://www.pythonguis.com/faq/pyqt5-vs-pyqt6/#:~:text=As%20we've%20discovered%2C%20there,d%20suggest%20starting%20with%20PyQt6.) between PyQt5 and PyQt6.
- We will use [`QPixmap`](https://doc.qt.io/qt-6/qpixmap.html) or [QBitmap](https://doc.qt.io/qt-6/qbitmap.html) to render the image.
- To make the elements resizable, the top-level widget needs to be a layout. Do this by right clicking outside of any element and selecting Layout.
- When rendering `QPixmap` directly from a `numpy` array, note that the two libraries treat `w` and `h` differently.

```
slice_np: np.ndarray = np.array([[65535, 0, 0, 0], [0, 0, 0, 65535]], dtype='uint16')
qImg: QImage = QImage(slice_np.data, slice_np.shape[1], slice_np.shape[0], QImage.Format_Grayscale16)
self.ui.image.setPixmap(QPixmap(qImg))
```

<img width="526" alt="image" src="https://user-images.githubusercontent.com/69875698/224999132-0f722c08-3a97-45b7-b2c2-ec2bd8580405.png">

Result

# `SimpleITK`

- For image processing (rotations, among a lot of other things)
- Can probably be used in the head circumference computation also
- [Supports `.nrrd` and `.nii` and `.nii.gz`](https://simpleitk.readthedocs.io/en/master/IO.html)

## How to use

- [SimpleITK tutorial](https://simpleitk.org/TUTORIAL/)
    - There are a few setup instructions.
    - There's also a [repo](https://github.com/SimpleITK/TUTORIAL) with 11 tutorial Jupyter notebooks.
        - SITK is pretty advanced so the tutorials cover **a lot**. You should skim.
        - Notebooks 0, 1, and 2 are useful for our project.
        - Just looking at the names of the other notebooks (i.e., haven't looked at the content), I (Jesse) don't think they'll be of use. Might be wrong.
    - There's also a list of tutorial YouTube videos. The notebooks are easily understandable though, so I recommend the notebooks.

# `opencv`

- For computing circumference from an image.

## How to use

- [Contours](https://docs.opencv.org/4.x/d4/d73/tutorial_py_contours_begin.html) (easy to understand)
- [findContours](https://docs.opencv.org/4.x/d3/dc0/group__imgproc__shape.html#gadf1ad6a0b82947fa1fe3c3d497f260e0) (full documentation)
- Run `contours, hierarchy = cv2.findContours(edges, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)`, where edges is a `np.ndarray` binary bitmap representing the contours of an image. `edges` should have 0 values for background and either 1 or 255 for foreground (arc length result will be the same).
- `contours` is then an array of contours that `findContours` detects.
- `contours[0]` would be a `np.ndarray` array of arrays that looks like `[[[122  76]] [[121  77]] [[107  77]] ... [[106  78]]]`, which represents boundary points of the contour, based on the documentation.
- There could be multiple contours (i.e. `contours[0]`, `contours[1]`, `contours[2]`...).
- `hierarchy` is explained in the `findContours` documentation. tl;dr it's a list with the same number of elements as `contours`. Each element has 4 elements, and the last one is the index of the parent contour. -1 if that contour has no parent.

# `warnings`, `functools`

- Not dependencies. These are built into Python.
- It's to be able to mark functions `@deprecated`.
  - See imgproc_helpers.py for an example.

# `pathlib`

- Also built into Python.
- Replaces `str` paths.
- Platform independent ('C:\\...' vs. 'Users/<user>/...` would be a problem with `str` but not `pathlib.Path`)
- [Python documentation](https://docs.python.org/3/library/pathlib.html)
- [FreeCodeCamp](https://www.freecodecamp.org/news/how-to-use-pathlib-module-in-python/)