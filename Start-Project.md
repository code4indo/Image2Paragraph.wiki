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