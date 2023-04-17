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
pip install gradio
```

![image](https://user-images.githubusercontent.com/70067620/232187279-4c3b0f7e-804f-4122-b468-568d4d2c5cad.png)

### Penjelasan 1 
Kode tersebut merupakan perintah pip yang digunakan untuk menginstal beberapa paket Python yang terkait dengan PyTorch, sebuah pustaka machine learning open-source yang sangat populer. Berikut adalah penjelasan detail dari kode tersebut:

1. pip install: Perintah ini digunakan untuk menginstal paket Python menggunakan pip, manajer paket Python yang 
torch==1.9.0+cu111: Paket ini adalah PyTorch dengan versi 1.9.0 dan dukungan CUDA 11.1. Angka "1.9.0" menunjukkan versi PyTorch yang akan diinstal, sementara "cu111" menunjukkan dukungan untuk NVIDIA CUDA Toolkit versi 11.1, yang memungkinkan akselerasi GPU saat menggunakan PyTorch.

2. torchvision==0.10.0+cu111: Torchvision adalah paket tambahan untuk PyTorch yang menyediakan dataset, model, dan alat bantu untuk visi komputer. Di sini, torchvision versi 0.10.0 diinstal dengan dukungan untuk CUDA 11.1, seperti yang ditunjukkan oleh "cu111".

3. torchaudio==0.9.0: Torchaudio adalah paket tambahan untuk PyTorch yang menyediakan dataset, model, dan alat bantu untuk audio. Di sini, torchaudio versi 0.9.0 diinstal.

4. -f https://download.pytorch.org/whl/torch_stable.html: Opsi -f (atau --find-links) digunakan untuk menyediakan URL tambahan tempat pip harus mencari paket yang akan diinstal. Dalam hal ini, URL yang diberikan adalah repositori roda (whl) PyTorch yang stabil, di mana paket PyTorch, torchvision, dan torchaudio yang kompatibel dengan versi dan spesifikasi yang diberikan dapat ditemukan.

Singkatnya, kode ini menginstal PyTorch versi 1.9.0 dengan dukungan CUDA 11.1, torchvision versi 0.10.0 dengan dukungan CUDA 11.1, dan torchaudio versi 0.9.0 menggunakan repositori roda PyTorch yang stabil.

### Penjelasan Detectron2
Detectron2 adalah sebuah pustaka open-source yang dikembangkan oleh Facebook AI Research (FAIR) untuk tugas-tugas visi komputer berbasis deep learning, khususnya dalam bidang deteksi objek, segmentasi semantik, segmentasi instans, dan pose estimation. Detectron2 merupakan penerus dari Detectron, pustaka deteksi objek awal dari FAIR.

Detectron2 dibangun menggunakan PyTorch, sebuah pustaka machine learning populer, dan menyediakan berbagai model state-of-the-art yang telah dilatih pada dataset seperti COCO, Cityscapes, dan LVIS. Beberapa model yang terdapat dalam pustaka ini meliputi Mask R-CNN, RetinaNet, Faster R-CNN, dan Cascade R-CNN.

Fungsi utama Detectron2 adalah sebagai berikut:
1. Menyediakan berbagai model state-of-the-art untuk deteksi objek, segmentasi semantik, segmentasi instans, dan pose estimation.
2. Memudahkan penelitian dan pengembangan dalam bidang visi komputer dengan menyediakan API yang fleksibel dan mudah digunakan.
3. Menyediakan alat-alat untuk pelatihan, evaluasi, dan inferensi model pada dataset kustom.

Detectron2 dirancang untuk memudahkan penelitian dalam bidang visi komputer dan membantu dalam pengembangan aplikasi yang memerlukan kemampuan deteksi objek, segmentasi, atau pose estimation berbasis deep learning.

### Penjelasan 3 
pip install -e . adalah perintah yang digunakan untuk menginstal paket Python secara "editable" atau "development mode" dari direktori saat ini. Berikut adalah penjelasan detail dari kode tersebut:

    pip install: Perintah ini digunakan untuk menginstal paket Python menggunakan pip, manajer paket Python yang populer.

    -e: Opsi ini menandakan bahwa paket harus diinstal dalam mode "editable" atau "development mode". Dalam mode ini, paket akan diinstal sebagai tautan ke direktori sumber kode saat ini, sehingga setiap perubahan yang Anda buat pada kode sumber akan segera tercermin dalam instalasi paket tanpa perlu menginstal ulang paket tersebut. Mode ini umum digunakan ketika Anda ingin mengembangkan atau mengubah kode sumber paket sambil menggunakannya dalam proyek lain.

    .: Tanda titik ini menunjukkan direktori saat ini sebagai lokasi sumber kode paket yang akan diinstal. Anda harus berada dalam direktori yang berisi file setup.py atau pyproject.toml dari paket yang ingin Anda instal dalam mode editable.

Dalam konteks kode yang Anda berikan sebelumnya, perintah pip install -e . digunakan untuk menginstal paket detectron2 dalam mode editable dari direktori "detectron2" yang diunduh sebelumnya. Dengan menginstal paket dalam mode ini, Anda dapat mengembangkan atau mengubah kode sumber detectron2 sambil menggunakannya dalam proyek Anda.


### Penjelasan 4
`pip install -U transformers` adalah perintah yang digunakan untuk menginstal atau memperbarui paket Python bernama "transformers" menggunakan pip, manajer paket Python yang populer. Berikut penjelasan detail dari kode tersebut:

1. **`pip install`**: Perintah ini digunakan untuk menginstal paket Python menggunakan pip.

2. **`-U`**: Opsi ini, yang merupakan singkatan dari `--upgrade`, menandakan bahwa jika paket "transformers" telah terinstal sebelumnya, perintah ini akan memperbaruinya ke versi terbaru yang tersedia. Jika paket belum terinstal, perintah ini akan menginstal versi terbaru.

3. **`transformers`**: Ini adalah nama paket yang akan diinstal atau diperbarui. Paket "transformers" adalah pustaka dari Hugging Face yang menyediakan model dan alat untuk bekerja dengan model berbasis Transformer, seperti BERT, GPT, T5, dan banyak lainnya. Pustaka ini sangat populer untuk tugas-tugas pemrosesan bahasa alami (NLP), seperti klasifikasi teks, ekstraksi informasi, terjemahan, dan lain-lain.

Dalam ringkasan, perintah `pip install -U transformers` digunakan untuk menginstal atau memperbarui paket "transformers" ke versi terbaru yang tersedia.

### Penjelasan 5 
`pip install --upgrade diffusers[torch]` adalah perintah yang digunakan untuk menginstal atau memperbarui paket Python bernama "diffusers" dengan dukungan tambahan untuk PyTorch, menggunakan pip, manajer paket Python yang populer. Berikut penjelasan detail dari kode tersebut:

1. **`pip install`**: Perintah ini digunakan untuk menginstal paket Python menggunakan pip.

2. **`--upgrade`**: Opsi ini menandakan bahwa jika paket "diffusers" telah terinstal sebelumnya, perintah ini akan memperbaruinya ke versi terbaru yang tersedia. Jika paket belum terinstal, perintah ini akan menginstal versi terbaru.

3. **`diffusers[torch]`**: Ini adalah nama paket yang akan diinstal atau diperbarui, dengan dukungan tambahan untuk PyTorch yang ditandai dengan `[torch]` di dalam tanda kurung siku. Paket "diffusers" mungkin menyediakan fungsionalitas yang dapat bekerja dengan atau tanpa PyTorch, dan dengan menyertakan `[torch]`, Anda memastikan bahwa Anda menginstal atau memperbarui paket dengan dukungan PyTorch.

Dalam ringkasan, perintah `pip install --upgrade diffusers[torch]` digunakan untuk menginstal atau memperbarui paket "diffusers" ke versi terbaru yang tersedia, dengan dukungan tambahan untuk PyTorch.

### Penjelasan 6 

`pip install setuptools==59.5.0` adalah perintah yang digunakan untuk menginstal versi spesifik (59.5.0) dari paket Python bernama "setuptools" menggunakan pip, manajer paket Python yang populer. Berikut penjelasan detail dari kode tersebut:

1. **`pip install`**: Perintah ini digunakan untuk menginstal paket Python menggunakan pip.

2. **`setuptools==59.5.0`**: Ini menunjukkan bahwa Anda ingin menginstal paket "setuptools" dengan versi 59.5.0. Setuptools adalah pustaka yang digunakan untuk mempermudah pembuatan, distribusi, dan instalasi paket Python. Setuptools juga menyediakan berbagai perintah dan fungsionalitas yang memudahkan penggunaan dan pengembangan paket Python.

Dengan menjalankan perintah ini, Anda akan menginstal atau menggantikan versi "setuptools" yang ada dengan versi 59.5.0. Perlu dicatat bahwa jika Anda menggunakan lingkungan virtual atau conda, perubahan ini hanya akan berdampak pada lingkungan yang aktif saat itu. Jika tidak, perubahan ini akan mempengaruhi instalasi Python secara global.

### Penjelasan 7 

`pip install git+https://github.com/facebookresearch/segment-anything.git` adalah perintah yang digunakan untuk menginstal paket Python langsung dari repositori GitHub, menggunakan pip, manajer paket Python yang populer. Berikut penjelasan detail dari kode tersebut:

1. **`pip install`**: Perintah ini digunakan untuk menginstal paket Python menggunakan pip.

2. **`git+https://github.com/facebookresearch/segment-anything.git`**: Ini menunjukkan bahwa Anda ingin menginstal paket Python langsung dari repositori GitHub yang diberikan, bukan dari PyPI (Python Package Index) yang merupakan sumber paket default. Format URL ini memulai dengan "git+" yang menunjukkan bahwa sumber kode berasal dari repositori Git, diikuti oleh URL repositori GitHub.

   Dalam hal ini, repositori yang ditargetkan adalah "segment-anything" dari "facebookresearch". Perintah ini akan mengunduh kode sumber repositori dan menginstal paket Python yang ada di dalamnya.

Dengan menjalankan perintah ini, Anda akan menginstal paket Python "segment-anything" langsung dari repositori GitHub yang diberikan, bukan dari PyPI.

### Penjelasan OPENMIM 

`pip install -U openmim` adalah perintah yang digunakan untuk menginstal atau memperbarui paket Python bernama "openmim" menggunakan pip, manajer paket Python yang populer. Berikut penjelasan detail dari kode tersebut:

1. **`pip install`**: Perintah ini digunakan untuk menginstal paket Python menggunakan pip.

2. **`-U`**: Opsi ini, yang merupakan singkatan dari `--upgrade`, menandakan bahwa jika paket "openmim" telah terinstal sebelumnya, perintah ini akan memperbaruinya ke versi terbaru yang tersedia. Jika paket belum terinstal, perintah ini akan menginstal versi terbaru.

3. **`openmim`**: Ini adalah nama paket yang akan diinstal atau diperbarui. Paket "openmim" (Open MIM - Model Integration Manager) adalah alat yang dikembangkan oleh OpenMMLab untuk mengelola berbagai model machine learning dan visi komputer, termasuk MMdetection, MMSegmentation, dan MMAction. OpenMIM menyediakan API yang konsisten untuk menginstal, mengunduh, dan menggunakan model-model tersebut, serta mengintegrasikannya ke dalam aplikasi Anda.

Dalam ringkasan, perintah `pip install -U openmim` digunakan untuk menginstal atau memperbarui paket "openmim" ke versi terbaru yang tersedia.

### Penjelasan mmcv
`mim install mmcv` adalah perintah yang digunakan untuk menginstal paket bernama "mmcv" menggunakan OpenMIM (Model Integration Manager) yang dikembangkan oleh OpenMMLab. Berikut penjelasan detail dari kode tersebut:

1. **`mim install`**: Perintah ini digunakan untuk menginstal paket yang terkait dengan OpenMMLab menggunakan OpenMIM. OpenMIM menyediakan API yang konsisten untuk mengelola berbagai model machine learning dan visi komputer.

2. **`mmcv`**: Ini adalah nama paket yang akan diinstal. Paket "mmcv" (MMCV - Multimedia Computer Vision) adalah utilitas dasar yang dikembangkan oleh OpenMMLab untuk memfasilitasi penelitian dan pengembangan dalam bidang computer vision. MMCV menyediakan berbagai fungsi seperti pengolahan gambar, pengolahan video, dan utilitas pelatihan yang diperlukan oleh berbagai proyek OpenMMLab seperti MMdetection, MMSegmentation, dan MMAction.

Dengan menjalankan perintah ini, Anda akan menginstal paket "mmcv" menggunakan OpenMIM, yang memungkinkan Anda untuk mengintegrasikan dan menggunakan fungsionalitas "mmcv" dalam aplikasi Anda.

### Penjelasan SpaCy
`pip install spacy` adalah perintah yang digunakan untuk menginstal paket Python bernama "spaCy" menggunakan pip, manajer paket Python yang populer. Berikut penjelasan detail dari kode tersebut:

1. **`pip install`**: Perintah ini digunakan untuk menginstal paket Python menggunakan pip.

2. **`spacy`**: Ini adalah nama paket yang akan diinstal. Paket "spaCy" adalah pustaka NLP (Natural Language Processing) yang kuat dan cepat untuk Python, yang dirancang khusus untuk produksi. SpaCy menyediakan berbagai fitur seperti tokenisasi, deteksi entitas bernama, parsing dependensi, dan banyak lagi. SpaCy juga mendukung berbagai bahasa dan menyediakan model pelatihan yang telah dilatih sebelumnya untuk memudahkan penggunaan.

Dengan menjalankan perintah ini, Anda akan menginstal paket "spaCy" yang memungkinkan Anda untuk mengintegrasikan dan menggunakan fungsionalitas NLP yang disediakan oleh spaCy dalam aplikasi Anda.

### Penjelasan en_core_web_sm

`python -m spacy download en_core_web_sm` adalah perintah yang digunakan untuk mengunduh dan menginstal model bahasa Inggris berukuran kecil ("en_core_web_sm") untuk pustaka NLP (Natural Language Processing) spaCy. Berikut penjelasan detail dari kode tersebut:

1. **`python -m`**: Perintah ini digunakan untuk menjalankan modul Python sebagai script. Dalam hal ini, modul yang akan dijalankan adalah "spacy".

2. **`spacy download`**: Ini adalah perintah yang diberikan kepada modul "spaCy" untuk mengunduh model bahasa yang sesuai. SpaCy menyediakan berbagai model bahasa yang telah dilatih sebelumnya untuk memudahkan penggunaan.

3. **`en_core_web_sm`**: Ini adalah model bahasa Inggris berukuran kecil yang disediakan oleh spaCy. Model ini mencakup berbagai fitur linguistik seperti tokenisasi, deteksi entitas bernama, parsing dependensi, dan lainnya. Model berukuran kecil ini cocok untuk penggunaan umum dan pengembangan, tetapi mungkin kurang akurat dibandingkan dengan model berukuran lebih besar yang disediakan oleh spaCy, seperti "en_core_web_md" (medium) dan "en_core_web_lg" (large).

Dengan menjalankan perintah ini, Anda akan mengunduh dan menginstal model bahasa Inggris berukuran kecil "en_core_web_sm" untuk pustaka spaCy, yang memungkinkan Anda untuk menggunakan fungsionalitas NLP untuk teks berbahasa Inggris dalam aplikasi Anda.




