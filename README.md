## Bus-Mounted Vision Sensing for Traffic Object Detection: BFTD and a Local--Global Attention Framework

## Highlights
1.	We construct BFTD, a dedicated benchmark for bus front-view object detection in urban traffic.
2.	BFTD reflects dense pedestrians, mixed traffic interactions, and frequent occlusions in real bus scenes.
3.	We propose YOLO-M2LA, a mechanism-oriented detection framework for bus front-view perception.
4.	CBS-SPD improves fine-grained information preservation during early downsampling.
5.	M2LA strengthens local-global context modeling for small and partially occluded targets.




## ABSTRACT:
Bus-mounted vision sensing provides a practical and complementary perspective for intelligent transportation systems, but reliable traffic object detection from bus front-view cameras remains challenging because elevated viewpoints induce severe scale skewness, dense interactions around bus stops and intersections, and frequent heterogeneous occlusion. To support this sensing scenario, we construct the Bus Front-view Traffic Dataset (BFTD), a high-resolution benchmark collected from forward-facing cameras mounted on multiple buses operating on urban routes during real-world service. BFTD contains 8,131 images and 56,137 annotated instances across five traffic-participant categories, covering dense pedestrians, mixed traffic flow, illumination variation, rain, fog, and occlusion-prone scenes. Based on the visual characteristics of bus-mounted cameras, we propose YOLO-M2LA, a local--global attention detection framework in which CBS-SPD preserves fine-grained information during early downsampling and M2LA couples multi-scale local context modeling with efficient global dependency aggregation. Extensive experiments on BFTD and public benchmarks show that the proposed framework improves detection accuracy, particularly for small and visually crowded targets, while maintaining a practical accuracy--efficiency trade-off. Dataset statistics, condition-specific evaluation, ablation analysis, and qualitative visualization further support the effectiveness of BFTD and YOLO-M2LA for vision-based traffic sensing. The dataset and implementation are publicly available online.


## installation
## Setup with Anaconda
step 1.Create conda environmrnt and install pytorch
```python
conda create -n pytorch2 python=3.9
conda activate pytorch2
```

step 2.Install torch and matched torchvision from pytorch.org.
The code was tested using conda install pytorch==2.1.1 torchvision==0.16.1 torchaudio==2.1.1 pytorch-cuda=11.8 -c pytorch -c nvidia

step 3. Install YOLO-M2LA
```bash
git clone https://github.com/wenzijingzi/YOLO-M2LA.git
cd YOLO-M2LA
pip install -r requirements.txt
```

## Bus Front-view Traffic Dataset (BFTD)

https://drive.google.com/drive/folders/1W7lCf7hhiq1xI5iRfB_51-dr1emCBYIA?usp=sharing
```python
<dataets_dir>
      │
      ├── images
      │      ├── train
      │      └── val
      │      └── test        
      ├── labels
      │      ├── train
      │      └── val
      │      └── test
      │      └── classes.txt
      └── imageset
             ├── train.txt
             └── val.txt
```
Train
```python
cd <YOLO-M2LA_dir>
python train.py
```
Detect
```python
cd <YOLO-M2LA_dir>
python detect.py
```
