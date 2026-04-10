## Bus Front-View Object Detection in Urban Traffic: BFVD and a Mechanism-Oriented Multi-Scale Linear Attention Framework

## Highlights
1.	We construct BFVD, a dedicated benchmark for bus front-view object detection in urban traffic.
2.	BFVD reflects dense pedestrians, mixed traffic interactions, and frequent occlusions in real bus scenes.
3.	We propose YOLO-M2LA, a mechanism-oriented detection framework for bus front-view perception.
4.	CBS-SPD improves fine-grained information preservation during early downsampling.
5.	M2LA strengthens local-global context modeling for small and partially occluded targets.




## ABSTRACT:
Bus front-view object detection is a safety-critical yet underexplored problem in intelligent public transportation. Unlike benchmarks designed mainly from the private-car perspective, bus-mounted front-view scenes exhibit two structural visual challenges: extreme scale skewness caused by the elevated viewpoint, where vulnerable road users frequently appear as very small targets at distance while vehicles dominate larger regions nearby; and heterogeneous dynamic occlusion arising from mixed traffic interactions around bus stops and intersections. To support this problem setting, we introduce the Bus Front-View Dataset (BFVD), a high-resolution dataset collected from forward-facing cameras mounted on multiple buses operating on multiple urban routes during real-world service. BFVD contains 8,131 images and 56,137 annotated instances across five traffic-participant categories, reflecting the actual object composition and visual complexity of urban bus front-view perception under diverse environmental conditions. Guided by the two structural challenges above, we propose YOLO-M2LA, a mechanism-oriented detection framework in which CBS-SPD is used to preserve fine-grained cues during early downsampling, while M2LA combines multi-scale local context modeling with efficient global dependency aggregation for occlusion-aware disambiguation. Extensive experiments on BFVD and public benchmarks demonstrate that the proposed framework consistently outperforms strong baselines, particularly for small and partially occluded targets, while maintaining a favorable accuracy--efficiency trade-off. The dataset and code are publicly available to support reproducible research.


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

## Bus Front-View Dataset (BFVD)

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
