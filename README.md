# yolov11-p2
yolov11 with P2 for small object detection

Based on [jahongir7174/YOLOv11-pt](https://github.com/jahongir7174/YOLOv11-pt), with an optional stride-4 (P2) detection layer.

### Installation

```
conda create -n YOLO python=3.12
conda activate YOLO
pip install -r requirements.txt
```

### Train

* Configure your dataset path in `main.py` for training
* Run `bash main.sh $ --train` for training, `$` is number of GPUs

### Test

* Configure your dataset path in `main.py` for testing
* Run `python main.py --test` for testing

### Small objects (P2)

* `--p2` adds a stride-4 detection layer, so the model detects at strides 4, 8, 16 and 32
* Run `bash main.sh $ --train --p2 --weights ./v11_n.pt` to train it starting from P3-P5 weights
* Add `--no-p5` to also drop the stride-32 layer (strides 4, 8 and 16), as in PC-YOLO11s. The model gets smaller, but
  expect worse results on large objects
* Training writes to `./weights/best.pt` and `./weights/last.pt`, so keep the starting weights elsewhere
* `--test` reads the architecture from `./weights/best.pt`; `--p2` and `--no-p5` only change the printed model size

### Optimizer

* `--optimizer sgd` (default) uses `max_lr`, `min_lr` and `weight_decay` from `utils/args.yaml`
* `--optimizer adamw` uses `adamw_max_lr`, `adamw_min_lr` and `adamw_weight_decay` instead

### Results

| Version | Epochs | Box mAP |                                                                              Download |
|:-------:|:------:|--------:|--------------------------------------------------------------------------------------:|
|  v11_n  |  600   |    38.6 |                                                            [Model](./weights/best.pt) |
| v11_n*  |   -    |    39.2 | [Model](https://github.com/jahongir7174/YOLOv11-pt/releases/download/v0.0.1/v11_n.pt) |
| v11_s*  |   -    |    46.5 | [Model](https://github.com/jahongir7174/YOLOv11-pt/releases/download/v0.0.1/v11_s.pt) |
| v11_m*  |   -    |    51.2 | [Model](https://github.com/jahongir7174/YOLOv11-pt/releases/download/v0.0.1/v11_m.pt) |
| v11_l*  |   -    |    53.0 | [Model](https://github.com/jahongir7174/YOLOv11-pt/releases/download/v0.0.1/v11_l.pt) |
| v11_x*  |   -    |    54.3 | [Model](https://github.com/jahongir7174/YOLOv11-pt/releases/download/v0.0.1/v11_x.pt) |

```
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.386
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.551
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.415
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.196
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.420
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.569
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.321
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.533
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.588
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.361
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.646
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.777
```

* `*` means that it is from original repository, see reference
* In the official YOLOv11 code, mask annotation information is used, which leads to higher performance

### Dataset structure

    ├── COCO 
        ├── images
            ├── train2017
                ├── 1111.jpg
                ├── 2222.jpg
            ├── val2017
                ├── 1111.jpg
                ├── 2222.jpg
        ├── labels
            ├── train2017
                ├── 1111.txt
                ├── 2222.txt
            ├── val2017
                ├── 1111.txt
                ├── 2222.txt

#### Reference

* https://github.com/ultralytics/ultralytics
* https://github.com/jahongir7174/YOLOv8-pt

#### Papers

* Hongkai Zhu and Xianghua Xie, "Enhanced YOLOv11n for small object detection in UAV imagery: higher accuracy with
  fewer parameters", Scientific Reports 16, 5536 (2026). [PMC12887013](https://pmc.ncbi.nlm.nih.gov/articles/PMC12887013/),
  [doi:10.1038/s41598-026-35301-2](https://doi.org/10.1038/s41598-026-35301-2)
* Zhou Wang, Yuting Su, Feng Kang, Lijin Wang, Yaohua Lin, Qingshou Wu, Huicheng Li and Zhiling Cai, "PC-YOLO11s: A
  Lightweight and Effective Feature Extraction Method for Small Target Image Detection", Sensors 25(2), 348 (2025).
  [doi:10.3390/s25020348](https://www.mdpi.com/1424-8220/25/2/348)
