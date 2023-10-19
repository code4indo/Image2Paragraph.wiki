### export OPENAI API KEY

### sementara 
```
export OPENAI_KEY=[YOUR KEY HERE]
python main.py  --image_src [image_path] --out_image_name [out_file_name]
```

### Env Variable Tetap
```
sudo nano /etc/environment
OPENAI_KEY=[YOUR KEY HERE]
source /etc/environment

```


### start deskripsi foto 
```
python main.py --image_src "/home/lambda_one/Desktop/Contoh-Arsip/0208.jpg"
```

### memulai dengan gradio 
```
python main_gradio.py
```

### Menjalankan Aplikasi Deskripsi Arsip Foto   
Lokasi project: /home/lambda_one/project/i2p   
URL Aplikasi: http://172.16.20.185:7860/   

Pilhan menjalankan: 
1. Screen
```
screen -ls 
screen -S i2p 
cd /home/lambda_one/project/i2p
conda activate i2p
python main_gradio.py # untuk versi indonesai 
python main_gradio_en.py # untuk versi inggris 
ctrl a + d   
```

2. Pycharm IDE
```
cd /home/lambda_one/project/i2p
pycharm . 
python main_gradio.py
```
membuat alias
```
alias pycharm='/home/lambda_one/.local/share/JetBrains/Toolbox/apps/pycharm-professional/bin/pycharm.sh'

```
