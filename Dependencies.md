Here are some quick summaries of our project's dependencies. Also see [Platform Selection](https://tarheels.live/comp523teamd/platform-selection/).

## SimpleITK

- For image processing (rotations, among a lot of other things)
- Can probably be used in the head circumference computation also
- [Supports `.nrrd` and `.nii` and `.nii.gz`](https://simpleitk.readthedocs.io/en/master/IO.html)

### How to use

- [SimpleITK tutorial](https://simpleitk.org/TUTORIAL/)
    - There are a few setup instructions.
    - There's also a [repo](https://github.com/SimpleITK/TUTORIAL) with 11 tutorial Jupyter notebooks.
        - SITK is pretty advanced so the tutorials cover **a lot**. You should skim.
        - Notebooks 0, 1, and 2 are useful for our project.
        - Just looking at the names of the other notebooks (i.e., haven't looked at the content), I (Jesse) don't think they'll be of use. Might be wrong.
    - There's also a list of tutorial YouTube videos. The notebooks are easily understandable though, so I recommend the notebooks.

## opencv

- For computing circumference from an image.
- See usage in Playground/circumference_algorithm/CircumferenceAlg.ipynb.
- Run `contours, hierarchy = cv2.findContours(edges, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)`, where edges is a `np.ndarray` binary bitmap representing the contours of an image. `edges` should have 0 values for background and either 1 or 255 for foreground (arc length result will be the same).
- `contours` is then an array of contours that `findContours` detects.
- `contours[0]` would be a `np.ndarray` array of arrays that looks like [[0, 1], [1, 2], [3, 4], ...], which I believe represents endpoints of lines in the contour.