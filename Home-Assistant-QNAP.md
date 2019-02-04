### Docker-compose
version: '3'
services:
  mqtt:
    container_name: MQTT
    restart: unless-stopped
    image: eclipse-mosquitto
    volumes:
      - /Public/home-container/mosquitto/config/mosquitto.conf:/mosquitto/config/mosquitto.conf
      - /Public/home-container/mosquitto/config/log:/mosquitto/log
      - /Public/home-container/mosquitto/data:/mosquitto/data
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "1883:1883"
      - "9001:9001"
   homeassistant:
    container_name: home-assistant
    restart: unless-stopped
    image: homeassistant/home-assistant    
    devices:
      - /dev/ttyACM0:/dev/ttyACM0
    volumes:
      - /Public/VM/home-container/hass-config:/config
    network_mode: host
    privileged: true



###
[ ] HA
[ ] MQTT
[ ]Caddy