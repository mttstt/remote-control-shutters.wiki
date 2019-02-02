### Docker-compose
    version: '3'
    services:
      homeassistant:
        container_name: home-assistant
        image: homeassistant/home-assistant:latest
        volumes:
          - /HAconfig:/config
          - /etc/localtime:/etc/localtime:ro
        devices:
          - /dev/ttyUSB0:/dev/ttyUSB0
          - /dev/ttyUSB1:/dev/ttyUSB1
          - /dev/ttyACM0:/dev/ttyACM0
        restart: always
          network_mode: host
      mosquitto:
        container_name: mosquitto
        image: eclipse-mosquitto:latest
        volumes:
          - /mosqitto/config:/mosquitto/config
          - /mosquitto/data:/mosquitto/data
          - /mosquitto/log:/mosquitto/log
        restart: always


###
[ ] HA
[ ] MQTT
[ ]Caddy