学習済みモデルダウンロード＋変換
```
wget https://pjreddie.com/media/files/yolov3.weights
python3 convert.py yolov3.cfg yolov3.weights model_data/yolo.h5
```
実行
```
python3 yolo_video.py --model=model_data/yolo.h5 --anchors=model_data/yolo_anchors.txt --classes=model_data/coco_classes.txt --image
Input image filename:images/pics/dog.jpg
```