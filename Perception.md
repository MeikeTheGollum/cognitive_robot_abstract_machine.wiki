This page will explain the current state as well as other important facts of the model that is used for this demonstration.
## Basic Information
The basis of the newly created model is a set of around 680 pictures that were taken in two different lighting and background settings. Each of the possible combination of light and background has around 150 pictures. 

The pictures were taken accordingly to the Wiki page on Perception of the SUTURO project and uses the hardware in the SUTURO lab.

Due to the small number of present and usable objects for this demonstration, the model is not as good as other trained YOLO8 models. Furthermore, the size and the similar coloring made it difficult to create a fully functioning model. If needed, the model can be re-trained with newly captured data. Please refer to the aforementioned section of the SUTURO wiki on the documentation repo.

## Current Work Setup
Currently Label Studio as well as the Docker that runs it and the YOLO08 model is located on the student PC in Michaela Kuempels office. 
Important files can be found at `Desktop\Meike `.

Label Studio and the currently trained YOLO08 model is running via a `docker-compose.yml`. This file can be found at `../Desktop/Meike/label-studio-ml-backend/label_studio_ml/examples/yolo/docker-compose.yml`. This compose file is needed because Label Studio requires a separately running model to be used as an imported one for the detection of objects.

If you want to re-train the model, please use this command directly in the path of the `yolo` folder. This is due to the aforementioned problems of the small amount of objects, their relatively small size and their similar coloring and non-distinguishing features (e.g. the avocado has the exact form as the mango).

`yolo detect train data=data.yaml model=yolov8s.pt epochs=150 imgsz=1280 batch=auto`

The s in _yolov8s.pt_ represents the small set of yolo and imgsz represents the quality/size of the picture. Theoretically, the higher the imgsz is the better the model should be. I also tested it with 960 as an input value. Of course, the higher the number the more time the training takes. The current PC, on which the Perception setup is running, is not strong enough to handle larger yolo models but feel free to try out different parameter sizes.

## Future Work