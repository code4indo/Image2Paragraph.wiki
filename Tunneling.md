Masuk ke terminal remote komputer dan jalankan perintah ini, sesuaikan port dengan aplikasi yang berjalan, 
pada umumnya gradio memulai dengan port 7860, 7861, dst
```
ssh -L 8888:127.0.0.1:7860 lambda_one@172.16.20.185
```

Buka browser dan akses alamat 127.0.0.1:8888