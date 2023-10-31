The key idea for this project is that, we need use some method to defined the patient's one gait cycye, for the flow use.
The defined gait cycle need robustness and accuracy. 

So, we need test some different method to do this.

1. YOLOv8 pose estimation
2. Mediapipe 
3. Detectron2
4. torchvision API
5. MMAction

## Change Dataloader API
📓 path: project/dataloader/data_loader.py

If want to define gait cycle, we need load whole video in one file.
But now, the method is that, automaic split whole video into 1 splitted video, and then return the [frames, label].
So I think need to change the dataloader to load the whole video.

### Static image
Here list some step for the static image process:
1. convert video file to image file
2. use pose estimation make the annotation
3. write the annotation into .txt annotation file
4. make dataset to load the static images and annotation files.
A strategy is that, we first define the one gait cycle into a annotation file, then use different annotation to load the video clip into the dataset.
Can referenc the flow repo:
🔗 https://github.com/RaivoKoot/Video-Dataset-Loading-Pytorch/tree/main

### Video
Here list the step for video process:
1. load one video.
2. use pose estimation to estimate the keypoint.
3. use keypoint to split the frame.
4. load the splitted frames into list/dict.
5. save the splitted frames, and prepare the dataset.
6. feed into the dataloader.

### Split Video first 
I foud if to chagne the API of Pytorchvideo, it's a little difficult.
So, maybe first prepare the gait cycle splitted video, is a good idea.

For the first way, I decide to use this way to prepare the datset.

## Memo
Until now, I direct extract 1s 8 frames from video format.
But I think it's necessary to prepare a dataloader to load the static image, or some other.
By this way, I can optimize the static image by myself. (not in video format).