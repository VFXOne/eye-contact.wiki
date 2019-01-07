Two scripts are provided and are operating the same way:

* ```video_from_ColumbiaGaze.py```
* ```video_from_MPIIGaze.py```

The script must be placed at the same level as the dataset root folder. Otherwise you must specify its path with the optional argument `--path`. 

A mandatory argument is the number of frames that you want the script to generate. Example:
```
video_from_ColumbiaGaze.py --number_of_frames 150
```
or
```
video_from_MPIIGaze.py --number_of_frames 150
```

By default the generated annotation file specifies what value correspond to which angle:
```
Frame index: <frame index> Phi: <phi angle> Theta: <theta angle>
```
But if you want to use this file with the provided `compare_angles.py`script you will have to deactivate the line annotations by using the `--annotate_line` argument, e.g.:
```
video_from_ColumbiaGaze.py --number_of_frames 200 --annotate_lines false
```
The name of the resulting video file will be indicated once the script has terminated.