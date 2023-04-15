### Persiapan
Download pretrained model dari segment anything dan grit 
```
cd [YOUR_PATH_TO_THIS_PROJECT]
mkdir pretrained_models
cd pretrained_models
wget -c https://dl.fbaipublicfiles.com/segment_anything/sam_vit_h_4b8939.pth
wget -c https://datarelease.blob.core.windows.net/grit/models/grit_b_densecap_objectdet.pth
cd ..
```

![image](https://user-images.githubusercontent.com/70067620/232185123-8f81f0b9-d89e-4d48-afa6-cf25ac883116.png)

### Install Lingkungan Pengembagan 
```
conda create --name i2p python=3.8 -y
conda activate i2p
pip install torch==1.9.0+cu111 torchvision==0.10.0+cu111 torchaudio==0.9.0 -f https://download.pytorch.org/whl/torch_stable.html

git clone https://github.com/facebookresearch/detectron2.git
cd detectron2
git checkout cc87e7ec
pip install -e .
cd ..
pip install -r requirements.txt
pip install -U transformers
pip install openai
pip install --upgrade diffusers[torch]
pip install setuptools==59.5.0
pip install git+https://github.com/facebookresearch/segment-anything.git
pip install -U openmim
mim install mmcv
pip install spacy
python -m spacy download en_core_web_sm
```

![image](https://user-images.githubusercontent.com/70067620/232187279-4c3b0f7e-804f-4122-b468-568d4d2c5cad.png)

