```txt
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data -e WEBUI_SECRET_KEY=lolzxii1234 --name open-webui --restart always ghcr.io/open-webui/open-webui:cuda
```
 
 We'll run this docker command to get the openweb ui up and running and then we'll do 
 
 ```txt
 ollama run model_name
 ```
 
 in the terminal to run the model in the terminal and openwebui automatically detects the running model in the terminal and we can use it just like any other gpt service.