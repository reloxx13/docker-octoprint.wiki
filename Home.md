# Quick Start

`curl -fsSL https://get.docker.com -o get-docker.sh`   
`sudo sh get-docker.sh`

`sudo usermod -aG docker your-user`   
`mkdir -p /home/pi/Docker/OctoPrint`

```
docker run -d \
--restart=unless-stopped \
--name=OctoPrint \
-p 1337:80 \
--device=/dev/ttyUSB0:/dev/ttyUSB0 \
-v /home/pi/Docker/OctoPrint/data:/data \
reloxx13/octoprint:latest
```

http://ipOfYourPi:1337   

Status check   
`docker ps`

## Recommendations
- Use Portainer Docker Container for easy an easy managment GUI for Docker.
- Auto Docker Image update with Watchtower Docker Container (Attention: will stop a running print on update)
