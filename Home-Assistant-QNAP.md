####  QNAP: docker-compose: HomeAssistant + Mosquitto + Caddy + Configurator + FtpServer + Doods + Rhasspy

version: '3.7'
services:
  mosquitto:
    container_name: mosquitto
    image: eclipse-mosquitto:latest
    restart: always
    ports:
      - 1883:1883
    volumes:
      - /share/Container/container-station-data/mosquitto/config:/mosquitto/config
      - /share/Container/container-station-data/mosquitto/data:/mosquitto/data
      - /share/Container/container-station-data/mosquitto/log:/mosquitto/log
  rhasspy:
    restart: always
    image: rhasspy/rhasspy
    ports:
      - 12101:12101
      - 12333:12333/udp
    volumes:
      - /share/Container/container-station-data/rhasspy/profiles:/profiles
      - /etc/localtime:/etc/localtime:ro
    devices:
        - /dev/snd:/dev/snd
    command: --user-profiles /profiles --profile it
    tty: true
  homeassistant:
    container_name: home-assistant
    image: homeassistant/home-assistant:latest
    restart: always
    ports:
      - 8123:8123
    volumes:
      - /share/Container/container-station-data/homeassistant:/config
      - /etc/localtime:/etc/localtime:ro
    depends_on:
      - mosquitto
  hass-configurator:
    image: "causticlab/hass-configurator-docker:x86_64"
    container_name: "hass-configurator"
    restart: always
    ports:
      - "3218:3218/tcp"
    volumes:
      - /share/Container/container-station-data/homeassistant:/config
  ftpserver:
    container_name: ftpserver
    image: bogem/ftp:latest
    restart: always
    environment:
      - FTP_USER=mttstt
      - FTP_PASS=mttstt
      - PASV_ADDRESS=192.168.1.108
    volumes:
      - /share/Container/container-station-data/homeassistant/www:/home/vsftpd
    ports:
      - "20:20/tcp"
      - "21:21/tcp"
      - "47400-47470:47400-47470"
  doods:
    container_name: doods
    image: snowzach/doods:noavx
    restart: always
    volumes:
      - "/etc/localtime:/etc/localtime:ro"
      - /share/Container/container-station-data/doods/models:/opt/doods/models
      - /share/Container/container-station-data/doods/config.yaml:/opt/doods/config.yaml
    ports:
      - "8080:8080/tcp"
  caddy:
    container_name: caddy
    image: caddy:latest
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      - ACME_AGREE=true
      - ENABLE_TELEMETRY=false
      - PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
    volumes:
      - type: bind
        source: /share/Container/container-station-data/caddy/Caddyfile
        target: /etc/caddy/Caddyfile
        read_only: true
      - /share/Container/container-station-data/caddy/site:/srv
      - /share/Container/container-station-data/caddy/caddy_data:/data
      - /share/Container/container-station-data/caddy/caddy_config:/config