Welcome to the st_sql wiki!

# Setup

Must use a virtual env


```
sudo apt update
sudo apt install python3-pip
python -m venv .venv
pip3 install streamlit
```

```
sudo apt install nginx
```

## Setup Streamlit Config

`(.venv) ubuntu@djtest:~/sapp$ cat ~/.streamlit/config.toml`

```
[server]
port=8502 # change port number. By default streamlit uses 8501 port
headless=true # This will eliminate automatically open browser

[browser] # This ip and port will show in command prompt
serverAddress = "154.114.57.34" # Put your Local IP or Domain Name
serverPort = 8502
```

## Setup Nginx Confi

`(.venv) ubuntu@djtest:~/sapp$ cat /etc/nginx/sites-available/streamlit`

```
server {
    listen 80;
    server_name 154.114.57.34;  # Change this to your domain


    location / {
        proxy_pass http://0.0.0.0:8502/;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

}
```

## Debug

`lsof -i :8502`

`pkill -f "streamlit"`


`ubuntu@djtest:~/sapp$ source .venv/bin/activate`

`(.venv) ubuntu@djtest:~/sapp$ deactivate`

`ubuntu@djtest:~/sapp$`


`(.venv) ubuntu@djtest:~/st_sql$ streamlit run app2.py`

`(.venv) ubuntu@djtest:~/st_sql$ git pull`

## References

https://docs.streamlit.io/library/get-started/installation#install-streamlit-on-macoslinux
https://medium.com/featurepreneur/streamlit-with-nginx-bde7a9a41e6c

https://github.com/marcskovmadsen/awesome-streamlit
