Requirements:
Python package manager: conda
GPU (tested on TITAN RTX)
Free space > 40 GB

Installation:
1.Dependency Installation:
conda env create -f environment.yml
conda activate RLSA
python setup.py develop
If conda install failed, install through pip:
pip install -r requirements.txt

2. Pytorch Installation (>=1.8):
Go to https://pytorch.org/ to install pytorch cuda version.

3.Spconv Installation:
To install spconv 2.x, please run the following commands (if you are using cuda 11.3):
pip install spconv-cu113

4.Bbx IOU cuda version compile
python opencood/utils/setup.py build_ext --inplace

Get Started:
cd RLSA
for launching attack:
python scripts/scene_generator.py 
for evaluate:
python scripts/evaluate.py

Structure of the repository:
RLSA/Pretrained_Detection_Models:save pretrains models
RLSA/data_utils: process dataset data