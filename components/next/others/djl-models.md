# DJL - Models

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to DJL](../djl-component.md)

These models come with the basic, PyTorch, TensorFlow and MXNet model zoos of DJL. Set the one that you want with `artifactId`, for example:

```text
djl:cv/object_detection?artifactId=ai.djl.pytorch:yolov8n
```

-   The start of the name tells which [dependencies](../djl-component.md#_djl_engine_implementation) you need
    
-   You can leave out the version at the end, as Camel does not use it
    
-   Camel takes the first model that fits. The options in the last column tell which ones there are
    
-   Apache MXNet has ended, so take a model for PyTorch when there is one
    

A kind of task that is not here has no model in these four zoos. There are more in the one for Hugging Face.

## CV - Image Classification

Application: `cv/image_classification`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| MLP | `ai.djl.zoo:mlp:0.0.3` | {dataset=mnist} |
| MLP | `ai.djl.mxnet:mlp:0.0.1` | {dataset=mnist} |
| ResNet | `ai.djl.zoo:resnet:0.0.2` | {layers=50, flavor=v1, dataset=cifar10} |
| ResNet | `ai.djl.pytorch:resnet:0.0.1` | {layers=50, dataset=imagenet} {layers=18, dataset=imagenet} {layers=101, dataset=imagenet} |
| ResNet | `ai.djl.tensorflow:resnet:0.0.1` | {flavor=v1, layers=50, dataset=imagenet} |
| ResNet | `ai.djl.mxnet:resnet:0.0.1` | {layers=18, flavor=v1, dataset=imagenet} {layers=50, flavor=v2, dataset=imagenet} {layers=101, dataset=imagenet} {layers=152, flavor=v1d, dataset=imagenet} {layers=50, flavor=v1, dataset=cifar10} |
| ResNet-18 | `ai.djl.pytorch:resnet18_embedding:0.0.1` | {} |
| SENet | `ai.djl.mxnet:senet:0.0.1` | {layers=154, dataset=imagenet} |
| SE-ResNeXt | `ai.djl.mxnet:se_resnext:0.0.1` | {layers=101, flavor=32x4d, dataset=imagenet} {layers=101, flavor=64x4d, dataset=imagenet} |
| ResNeSt | `ai.djl.mxnet:resnest:0.0.1` | {layers=14, dataset=imagenet} {layers=26, dataset=imagenet} {layers=50, dataset=imagenet} {layers=101, dataset=imagenet} {layers=200, dataset=imagenet} {layers=269, dataset=imagenet} |
| SqueezeNet | `ai.djl.mxnet:squeezenet:0.0.1` | {flavor=1.0, dataset=imagenet} |
| MobileNet | `ai.djl.tensorflow:mobilenet:0.0.1` | {flavor=v2, dataset=imagenet} |
| MobileNet | `ai.djl.mxnet:mobilenet:0.0.1` | {flavor=v1, multiplier=0.25, dataset=imagenet} {flavor=v1, multiplier=0.5, dataset=imagenet} {flavor=v1, multiplier=0.75, dataset=imagenet} {flavor=v1, multiplier=1.0, dataset=imagenet} {flavor=v2, multiplier=0.25, dataset=imagenet} {flavor=v2, multiplier=0.5, dataset=imagenet} {flavor=v2, multiplier=0.75, dataset=imagenet} {flavor=v2, multiplier=1.0, dataset=imagenet} {flavor=v3\_small, multiplier=1.0, dataset=imagenet} {flavor=v3\_large, multiplier=1.0, dataset=imagenet} |
| GoogLeNet | `ai.djl.mxnet:googlenet:0.0.1` | {dataset=imagenet} |
| Darknet | `ai.djl.mxnet:darknet:0.0.1` | {layers=53, flavor=v3, dataset=imagenet} |
| Inception v3 | `ai.djl.mxnet:inceptionv3:0.0.1` | {dataset=imagenet} |
| AlexNet | `ai.djl.mxnet:alexnet:0.0.1` | {dataset=imagenet} |
| VGGNet | `ai.djl.mxnet:vgg:0.0.1` | {layers=11, dataset=imagenet} {layers=13, dataset=imagenet} {layers=16, dataset=imagenet} {layers=19, dataset=imagenet} {flavor=batch\_norm, layers=11, dataset=imagenet} {flavor=batch\_norm, layers=13, dataset=imagenet} {flavor=batch\_norm, layers=16, dataset=imagenet} {flavor=batch\_norm, layers=19, dataset=imagenet} |
| DenseNet | `ai.djl.mxnet:densenet:0.0.1` | {layers=121, dataset=imagenet} {layers=161, dataset=imagenet} {layers=169, dataset=imagenet} {layers=201, dataset=imagenet} |
| Xception | `ai.djl.mxnet:xception:0.0.1` | {flavor=65, dataset=imagenet} |

## CV - Object Detection

Application: `cv/object_detection`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| SSD | `ai.djl.zoo:ssd:0.0.2` | {flavor=tiny, dataset=pikachu} |
| SSD | `ai.djl.pytorch:ssd:0.0.1` | {size=300, backbone=resnet50, dataset=coco} |
| SSD | `ai.djl.tensorflow:ssd:0.0.1` | {backbone=mobilenet\_v2, dataset=openimages\_v4} |
| SSD | `ai.djl.mxnet:ssd:0.0.1` | {size=512, backbone=resnet50, flavor=v1, dataset=voc} {size=512, backbone=vgg16, flavor=atrous, dataset=coco} {size=512, backbone=mobilenet1.0, dataset=voc} {size=300, backbone=vgg16, flavor=atrous, dataset=voc} |
| YOLO | `ai.djl.mxnet:yolo:0.0.1` | {dataset=voc, version=3, backbone=darknet53, imageSize=320} {dataset=voc, version=3, backbone=darknet53, imageSize=416} {dataset=voc, version=3, backbone=mobilenet1.0, imageSize=320} {dataset=voc, version=3, backbone=mobilenet1.0, imageSize=416} {dataset=coco, version=3, backbone=darknet53, imageSize=320} {dataset=coco, version=3, backbone=darknet53, imageSize=416} {dataset=coco, version=3, backbone=darknet53, imageSize=608} {dataset=coco, version=3, backbone=mobilenet1.0, imageSize=320} {dataset=coco, version=3, backbone=mobilenet1.0, imageSize=416} {dataset=coco, version=3, backbone=mobilenet1.0, imageSize=608} |
| YOLOv5 | `ai.djl.pytorch:yolo5s:0.0.1` | {} |
| YOLOv8 | `ai.djl.pytorch:yolov8n:0.0.1` | {} |

## CV - Semantic Segmentation

Application: `cv/semantic_segmentation`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| DeepLabV3 | `ai.djl.pytorch:deeplabv3:0.0.1` | {backbone=resnet50, flavor=v1b, dataset=coco} |

## CV - Instance Segmentation

Application: `cv/instance_segmentation`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| Mask R-CNN | `ai.djl.mxnet:mask_rcnn:0.0.1` | {backbone=resnet18, flavor=v1b, dataset=coco} {backbone=resnet101, flavor=v1d, dataset=coco} |

## CV - Pose Estimation

Application: `cv/pose_estimation`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| Simple Pose | `ai.djl.mxnet:simple_pose:0.0.1` | {backbone=resnet18, flavor=v1b, dataset=imagenet} {backbone=resnet50, flavor=v1b, dataset=imagenet} {backbone=resnet101, flavor=v1d, dataset=imagenet} {backbone=resnet152, flavor=v1b, dataset=imagenet} {backbone=resnet152, flavor=v1d, dataset=imagenet} |

## CV - Action Recognition

Application: `cv/action_recognition`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| Action Recognition | `ai.djl.mxnet:action_recognition:0.0.1` | {backbone=vgg16, dataset=ucf101} {backbone=inceptionv3, dataset=ucf101} |

## CV - Image Generation

Application: `cv/image_generation`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| CycleGAN | `ai.djl.pytorch:cyclegan:0.0.1` | {artist=cezanne} {artist=monet} {artist=ukiyoe} {artist=vangogh} |
| BigGAN | `ai.djl.pytorch:biggan-deep:0.0.1` | {layers=12, size=128, dataset=imagenet} {layers=24, size=256, dataset=imagenet} {layers=12, size=512, dataset=imagenet} |

## NLP - Question Answer

Application: `nlp/question_answer`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| BertQA | `ai.djl.pytorch:bertqa:0.0.1` | {modelType=distilbert, size=base, cased=false, dataset=SQuAD} {modelType=distilbert, size=base, cased=true, dataset=SQuAD} {backbone=bert, cased=false, dataset=SQuAD} {backbone=bert, cased=true, dataset=SQuAD} {backbone=distilbert, cased=true, dataset=SQuAD} |
| BertQA | `ai.djl.mxnet:bertqa:0.0.1` | {backbone=bert, dataset=book\_corpus\_wiki\_en\_uncased} |

## NLP - Sentiment Analysis

Application: `nlp/sentiment_analysis`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| DistilBERT | `ai.djl.pytorch:distilbert:0.0.1` | {backbone=distilbert, dataset=sst} |

## Time Series - Forecasting

Application: `timeseries/forecasting`

  
| Model family | Artifact ID | Options |
| --- | --- | --- |
| DeepAR | `ai.djl.pytorch:deepar:0.0.1` | {dataset=m5forecast} |
| DeepAR | `ai.djl.mxnet:deepar:0.0.1` | {dataset=airpassengers} {dataset=m5forecast} |