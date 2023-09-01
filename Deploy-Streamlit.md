# Deploy Methods

https://unixcop.com/how-to-install-streamlit-and-deploy-a-streamlit-application-on-centos-8/

```
ubuntu@djtest:~/scripts$ nohup streamlit run gpu_logs2.py 2>&1 | ts "[%Y-%m-%d %H:%M:%S]" >> streamlit.log &
```