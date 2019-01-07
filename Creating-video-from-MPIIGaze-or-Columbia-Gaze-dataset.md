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

By default the generated annotation file does not specifies what value correspond to which angle:
```
<frame index> <phi angle> <theta angle>
```
The annotation file must have this format to work with the `compare_angles.py` script also provided. But if you want to see what value correspond to what, you can do so by running the script with this optional argument:
```
video_from_ColumbiaGaze.py --number_of_frames 200 --annotate_lines true
```
The name of the resulting video file will be indicated once the script has terminated.