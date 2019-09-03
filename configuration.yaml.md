	homeassistant:
	#   # Name of the location where Home Assistant is running
	#   name: Home 
	#   # Location required to calculate the time the sun rises and sets
	#   latitude: 45.503147
	#   longitude: 12.306890
	#   # Impacts weather/sunrise data (altitude above sea level in meters)
	#   elevation: 0
	#   # metric for Metric, imperial for Imperial
	#   unit_system: metric
	#   # Pick yours from here: http://en.wikipedia.org/wiki/List_of_tz_database_time_zones
	#   time_zone: Europe/Rome
	#   # Customization file
	#   customize: !include customize.yaml
	#   packages: !include_dir_named packages
	#   auth_providers:
	#   - type: homeassistant
	#   - type: legacy_api_password
		# api_password: !secret http_password

	  whitelist_external_dirs:
		- /config/webcam

	system_health:

	# Show links to resources in log and frontend
	# introduction:

	# Enables the frontend
	frontend:

	# Enables configuration UI
	config:

	person:

	http:
	  base_url: https://smatteo.dlinkddns.com
	  ip_ban_enabled: false


	# Checks for available updates
	# Note: This component will send some information about your system to
	# the developers to assist with development of Home Assistant.
	# For more information, please see:
	# https://home-assistant.io/blog/2016/10/25/explaining-the-updater/
	updater:
	  # Optional, allows Home Assistant developers to focus on popular components.
	  # include_used_components: true

	# Discover some devices automatically
	discovery:

	# Allows you to issue voice commands from the frontend in enabled browsers
	conversation:

	# Enables support for tracking state changes over time
	history:
	  exclude:
		entities:
		  - input_number.alarm_weekdays_minutes
		  - input_number.alarm_weekdays_hours
		  - input_number.alarm_weekend_minutes
		  - input_number.alarm_weekend_hours
		  - input_number.alarm_summerafternoon_minutes
		  - input_number.alarm_summerafternoon_hours

	# View all events in a logbook
	logbook:

	# Enables a map showing the location of tracked devices
	map:

	# Track the sun
	sun:


	# Sensors
	sensor:
	  # Weather prediction
	  - platform: yr
	  #  
	  - platform: mqtt
		name: "Umidità corridoio"
		unit_of_measurement: '%'
		state_topic: "/RfGateway/Ambiente/Humidity"
	  #    
	  - platform: mqtt
		name: "Temperatura corridoio"
		unit_of_measurement: '°C'
		state_topic: "/RfGateway/Ambiente/Temperature"
	  #
	  - platform: mqtt
		name: "Consumi accumulati"
		unit_of_measurement: 'Wh'
		state_topic: "/Contatore Enel/ImpulsoWatt/Total"
	  #  
	  - platform: mqtt
		name: "Consumi istantanei"
		unit_of_measurement: 'Wh'
		state_topic: "/Contatore Enel/ImpulsoWatt/Count"
	  #
	  - platform: mqtt
		name: "Temperatura sala"
		unit_of_measurement: '°C'
		state_topic: "/sala/clima/Temperature"
	  #    
	  - platform: mqtt
		name: "Umidità sala"
		unit_of_measurement: '%'
		state_topic: "/sala/clima/Humidity"
	  #
	  - platform: mqtt
		name: "Aurora Inverter"
		unit_of_measurement: 'Watt'
		state_topic: "/Aurora/Inverter/DailyEnergy"
	  #    
	  - platform: mqtt
		name: "Wifi NAT - uptime"
		unit_of_measurement: '%'
		state_topic: "/WiFi/ESPRouter_235f25/system/Uptime"
	  #    
	  - platform: mqtt
		name: "Wifi NAT - numero stazioni"
		unit_of_measurement: '%'
		state_topic: "/WiFi/ESPRouter_235f25/system/NoStations"
	  ### AURORA Inverter Watt    
	  - platform: rest
		resource: http://192.168.1.106/json?view=sensorupdate
		name: "DailyEnergy"
		unit_of_measurement: 'Watt'
		value_template: '{{ value_json.Sensors[0].TaskValues[0].Value }}' # Sensors[X] is the sensor index as seen in the frontend page
		scan_interval: 60 # Not sure if this is supported by the RESTful sensor, but putting it there anyways
	  #
	  - platform: qnap
		host: 192.168.1.108
		port: 8888  # Optional; default is 8080
		ssl: false # Optional; default is false
		username: !secret qnap_username
		password: !secret qnap_password
		drives: # Optional; all drives will be monitored by default
		  - 0:1
		  - 0:2
		nics: # Optional; all NICs will be monitored by default
		  - eth1
		volumes: # Optional; all volumes will be monitored by default
		  - DataVol1
		monitored_conditions:
		  - status
		  - cpu_temp
		  - cpu_usage
		  - memory_free
		  - memory_used
		  - memory_percent_used
		  - network_link_status
		  - drive_smart_status
		  - drive_temp
		  - volume_size_used
		  - volume_size_free
		  - volume_percentage_used
		  - network_tx
		  - network_rx
	 
	  - platform: template
		### ALARM
		sensors:
		  alarm_weekday_time:
			  friendly_name: 'Alarm Time Weekdays'
			  value_template: >-
				  {{ "%0.02d:%0.02d" | format(states("input_number.alarm_weekday_hour") | int, states("input_number.alarm_weekday_minutes") | int) }}
		  alarm_weekend_time:
			  friendly_name: 'Alarm Time Weekend'
			  value_template: >-
				  {{ "%0.02d:%0.02d" | format(states("input_number.alarm_weekend_hour") | int, states("input_number.alarm_weekend_minutes") | int) }}
		  alarm_summer_afternoon:
			  friendly_name: 'Alarm Summer Afternoon'
			  value_template: >-
				  {{ "%0.02d:%0.02d" | format(states("input_number.alarm_summerafternoon_hour") | int, states("input_number.alarm_summerafternoon_minutes") | int) }}          
		  ### Samsung Temperature outdoor
		  outdoor_temp:
			friendly_name: "Temperatura esterna"
			unit_of_measurement: '°C'
			#value_template: "{{ state_attr('climate.Climatizzatore', 'device_state') }}"
			entity_id: 'climate.Climatizzatore'
			#value_template: "{{ value_json.device_state.AC_OUTDOOR_TEMP }}"
			value_template: '{{ (((((state_attr("climate.Climatizzatore", "device_state")).split("AC_OUTDOOR_TEMP")[1].split("\"")[2]) | int)-32)*0.55 )|round(2) }}'

		  ### Samsung Temperature indoor
		  indoor_temp:
			friendly_name: "Temperatura interna"
			unit_of_measurement: '°C'
			entity_id: 'climate.Climatizzatore'
			value_template: "{{ state_attr('climate.Climatizzatore', 'current_temperature') }}"
		
	   ### ALARM
	  - platform: time_date
		display_options:
		  - 'time'
		  
	binary_sensor:
	  - platform: rest
		name: "Foscam Motion Sensor"
		resource: http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?cmd=getDevState&usr=admin&pwd=admin
		device_class: motion
		scan_interval: 5
		value_template: >-
		  {%- if "<motionDetectAlarm>2</motionDetectAlarm>" in value -%}
			{{ true }}
		  {%- else -%}
			{{ false }}
		  {%- endif -%}

		  

	image_processing:      
	##########################################################
	## Tensorflow
	##########################################################
	#   - platform: tensorflow
	#     scan_interval: 604800
	#     source:
	#      - entity_id: camera.foscam
	#    file_out:
	#     - "/config/www/tensorflow/{{ camera_entity.split('.')[1] }}_latest.jpg"
	#     - "/config/www/tensorflow/{{ camera_entity.split('.')[1] }}_{{ now().strftime('%Y%m%d_%H%M%S') }}.jpg"
	#    model:
	#      graph: /config/tensorflow/frozen_inference_graph.pb
	#     categories: 
	#        - dog
	#        - person      
		  
		  
	# Text to speech
	tts:
	  - platform: google_translate
		service_name: google_say
		base_url: http://192.168.1.108:8123
		cache: true
		cache_dir: /tmp/tts
		time_memory: 300
		language: 'it'

	# Cloud
	# cloud:

	# group: !include groups.yaml
	automation: !include automations.yaml
	script: !include scripts.yaml

	climate:
	  - platform: climate_ip
		config_file: 'samsung_2878.yaml'
		ip_address: '192.168.1.103'
		token: '4426db27-417e-4315-b84e-4f7e2ff83968'
		cert: 'ac14k_m.pem'
		mac: 'BC:8C:CD:AB:06:24'
		name: Climatizzatore
		debug: true
		poll: enable
	  - platform: generic_thermostat
		name: Riscaldamento
		heater: switch.caldaia
		target_sensor: sensor.indoor_temp
		min_temp: 17
		max_temp: 28
		ac_mode: false
		target_temp: 21
		cold_tolerance: 0.3
		hot_tolerance: 0
		min_cycle_duration:
		  seconds: 5
	#    keep_alive:
	#      minutes: 3
		initial_hvac_mode: "off"
		away_temp: 16
		precision: 0.5


	mqtt:
	  discovery: true
	  broker: 192.168.1.108

	# Enable the auth component
	auth:

	owntracks:
	  max_gps_accuracy: 200
	  waypoints: true
	  mqtt_topic: "owntracks/#"
	  events_only: true

	device_tracker:
	  - platform: nmap_tracker
		hosts: 192.168.1.0/24
		interval_seconds: 120
		exclude:
		  - 192.168.1.108

	ifttt:
	  key: bD_VR-uKNWKOscG78Eq1y1

	input_boolean:
	  lucesala:
		name: Notify luce sala
		initial: off
		icon: mdi:lightbulb-outline
	  #### ALARM
	  alarm_weekday_enabled:
		name: Weekdays
	#    initial: off
		icon: mdi:calendar
	  alarm_weekend_enabled:
		name: Weekend
	#    initial: off
		icon: mdi:calendar    
	  alarm_summerafternoon_enabled:
		name: Summer Afternoon
	#    initial: off
		icon: mdi:calendar    
		
	switch:
	  - platform: template
		switches:
		  luce_sala:
			friendly_name: Luce sala
			value_template: '{{ states.input_boolean.lucesala.state }}'
			turn_on:
			  - service: ifttt.trigger
				data_template: {"event":"luce_accesa"}
			  - service: homeassistant.turn_on
				entity_id: input_boolean.lucesala
			turn_off:
			  - service: ifttt.trigger
				data_template: {"event":"luce_spenta"}
			  - service: homeassistant.turn_off
				entity_id: input_boolean.lucesala
			icon_template: >-
			  {% if  states.input_boolean.lucesala.state  %}
				mdi:lamp
			  {% else %}
				mdi:radio
			  {% endif %}

	  - platform: template
		switches:
		  canc:
			friendly_name: Cancello auto
			value_template: "false"
			turn_on:
			  service: shell_command.on_canc
			turn_off:
			  service: shell_command.on_canc
			icon_template: >
			  {% if  states.input_boolean.canc.state  %}
				mdi:gate
			  {% else %}
				mdi:gate
			  {% endif %}

	  # Air conditioner Samsung         
	  - platform: template
		switches:
		  purify:
			value_template: "{{ is_state_attr('climate.Climatizzatore', 'purify', 'on') }}"
			turn_on:
			  service: climate.climate_ip_set_property
			  data:
				entity_id: climate.Climatizzatore
				purify: 'on'
			turn_off:
			  service: climate.climate_ip_set_property
			  data:
				entity_id: climate.Climatizzatore
				purify: 'off'
	  - platform: template
		switches:
		  auto_clean:
			value_template: "{{ is_state_attr('climate.Climatizzatore', 'auto_clean', 'on') }}"
			turn_on:
			  service: climate.climate_ip_set_property
			  data:
				entity_id: climate.Climatizzatore
				auto_clean: 'on'
			turn_off:
			  service: climate.climate_ip_set_property
			  data:
				entity_id: climate.Climatizzatore
				auto_clean: 'off'
				
	  - platform: mqtt
		name: Caldaia
		state_topic: "Caldaia/gpio/0"
		command_topic: "Caldaia/gpio/0"
		payload_on: 0
		payload_off: 1
		optimistic: true
		qos: 0
		retain: true
		icon: mdi:radiator
		
	  - platform: command_line
		switches:
		  foscam_motion:
			friendly_name: Foscam Motion Detection
			command_on: 'curl -k "http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?usr=admin&pwd=admin&cmd=setMotionDetectConfig&isEnable=1" ' 
			command_off: 'curl -k "http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?usr=admin&pwd=admin&cmd=setMotionDetectConfig&isEnable=0" '
			command_state: 'curl -k --silent "http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?usr=admin&pwd=admin&cmd=getMotionDetectConfig" '
			value_template: "{{ value | regex_findall_index('<isEnable>(.*)</isEnable>') == '1' }}"
			
	  - platform: command_line
		switches:
		  foscam_irled:
			friendly_name: Foscam IR Led
			command_on: 'curl -k "http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?usr=admin&pwd=admin&cmd=openInfraLed" ' 
			command_off: 'curl -k "http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?usr=admin&pwd=admin&cmd=closeInfraLed" '
			command_state: 'curl -k --silent "http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?usr=admin&pwd=admin&cmd=getDevState" '
			value_template: "{{ value | regex_findall_index('<infraLedState>(.*)</infraLedState>') == '1' }}"
			
			
			
			
			
			

		  
			  
	panel_iframe:
	  configurator:
		title: Configurator
		icon: mdi:wrench
	#    dirsfirst: true
	#    enforce_basepath: true
		url: http://192.168.1.108:3218


	camera:
	 # Foscam
	  - platform: foscam
		ip: 192.168.1.121
		username: !secret foscam_username
		password: !secret foscam_password
		name: Giardino
	 # Tenvis
	  - platform: ffmpeg
		input: rtsp://admin:admin@192.168.1.127/video1
		name: Sala


	# stream:    
		
	google_assistant:
	  project_id: homea-fec1b
	  api_key: !secret googleAPI
	  exposed_domains:
		- switch
		- light
		- cover
		- climate
	  entity_config:
		#
		covers.blind_cuc:
		  name: Tapparella
		  room: Cucina
		#
		covers.blind_rip:
		  name: Tapparella
		  room: Ripostiglio
		#  
		covers.blind_sala:
		  name: Tapparella
		  room: Sala
		#
		covers.blind_sala_pic:
		  name: Tapparella piccola
		  room: Sala
		#  
		covers.blind_bagno:
		  name: Tapparella
		  room: Bagno
		#
		covers.blind_bagno_pic:
		  name: Tapparella
		  room: Bagnetto
		#  
		covers.blind_cam:
		  name: Tapparella
		  room: Camera genitori
		#  
		covers.blind_nonna:
		  name: Tapparella
		  room: Camera nonna
		#  
		switch.luce_sala:
		  name: Bajour
		  room: Sala
		#  
		media_player.chromecast:
		  name: Chromecast
		  room: Camera
		#  
		media_player.google_home:
		  name: GoogleHome
		  room: Sala  
		group.all_automations:
		  expose: false    
		
		

	media_extractor:
	#  default_query: worst
	#  customize:
	#    media_player.chromecast:
	#     video: bestvideo
	#      music: bestaudio[ext=mp3]

	shell_command:
	  on_canc: "curl -X GET http://192.168.1.119/control?cmd=rftx,canc"
	  off_canc: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,canc"
	  log: /bin/bash -c "[ -d /config/log/$(date +%Y-%m) ] || mkdir /config/log/$(date +%Y-%m); echo '{{ now().strftime("%Y-%m-%d %H:%M:%S") }} {{text}}' >> /config/log/$(date +%Y-%m)/day-$(date +%d).log"
	  open_blind_all: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up0"
	  close_blind_all: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do0"
	  stop_blind_all: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st0"
	  open_blind_zonagiorno: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,upZg"
	  close_blind_zonagiorno: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,doZg"
	  stop_blind_zonagiorno: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,stZg"
	#  open_blind_bimbe: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up1"
	#  close_blind_bimbe: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do1"
	#  stop_blind_bimbe: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st1"
	  open_blind_nonna: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up2"
	  close_blind_nonna: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do2"
	  stop_blind_nonna: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st2"
	  open_blind_bagno: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up3"
	  close_blind_bagno: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do3"
	  stop_blind_bagno: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st3"
	  open_blind_cam: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up4"
	  close_blind_cam: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do4"
	  stop_blind_cam: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st4"
	  open_blind_bagno_pic: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up5"
	  close_blind_bagno_pic: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do5"
	  stop_blind_bagno_pic: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st5"
	  open_blind_sala_pic: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up6"
	  close_blind_sala_pic: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do6"
	  stop_blind_sala_pic: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st6"
	  open_blind_sala: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up7"
	  close_blind_sala: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do7"
	  stop_blind_sala: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st7"
	  open_blind_rip: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up8"
	  close_blind_rip: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do8"
	  stop_blind_rip: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st8"
	  open_blind_cuc: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,up9"
	  close_blind_cuc: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,do9"
	  stop_blind_cuc: "/usr/bin/curl -X GET http://192.168.1.119/control?cmd=rftx,st9"


	cover:
	  - platform: template
		covers:
		  blind_all:
			friendly_name: "Tapparelle"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_all
			close_cover:
			  service: shell_command.close_blind_all
			stop_cover:
			  service: shell_command.stop_blind_all
		  blind_zonagiorno:
			friendly_name: "Zona giorno"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_zonagiorno
			close_cover:
			  service: shell_command.close_blind_zonagiorno
			stop_cover:
			  service: shell_command.stop_blind_zonagiorno
	#      blind_bimbe:
	#        friendly_name: "Tapparella camera bimbe"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
	#        position_template: 50
	#        open_cover:
	#          service: shell_command.open_blind_bimbe
	#        close_cover:
	#          service: shell_command.close_blind_bimbe
	#        stop_cover:
	#          service: shell_command.stop_blind_bimbe
		  blind_nonna:
			friendly_name: "Tapparella camera nonna"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_nonna
			close_cover:
			  service: shell_command.close_blind_nonna
			stop_cover:
			  service: shell_command.stop_blind_nonna
		  blind_bagno:
			friendly_name: "Tapparella bagno grande"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_bagno
			close_cover:
			  service: shell_command.close_blind_bagno
			stop_cover:
			  service: shell_command.stop_blind_bagno
		  blind_cam:
			friendly_name: "Tapparella camera genitori"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_cam
			close_cover:
			  service: shell_command.close_blind_cam
			stop_cover:
			  service: shell_command.stop_blind_cam
		  blind_bagno_pic:
			friendly_name: "Tapparella bagno piccolo"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_bagno_pic
			close_cover:
			  service: shell_command.close_blind_bagno_pic
			stop_cover:
			  service: shell_command.stop_blind_bagno_pic
		  blind_sala_pic:
			friendly_name: "Tapparella piccola sala"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_sala_pic
			close_cover:
			  service: shell_command.close_blind_sala_pic
			stop_cover:
			  service: shell_command.stop_blind_sala_pic
		  blind_sala:
			friendly_name: "Tapparella grande sala"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_sala
			close_cover:
			  service: shell_command.close_blind_sala
			stop_cover:
			  service: shell_command.stop_blind_sala
		  blind_rip:
			friendly_name: "Tapparella ripostiglio"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_rip
			close_cover:
			  service: shell_command.close_blind_rip
			stop_cover:
			  service: shell_command.stop_blind_rip
		  blind_cuc:
			friendly_name: "Tapparella cucina"
		  #  value_template: "{{ states('sensor.blind_salapic')|float > 0 }}"
			position_template: 50
			open_cover:
			  service: shell_command.open_blind_cuc
			close_cover:
			  service: shell_command.close_blind_cuc
			stop_cover:
			  service: shell_command.stop_blind_cuc
			

	#======   ALARM ======================================

	input_number:
	  alarm_weekday_hour:
		name: Hours
		icon: mdi:timer
	#    initial: 8
		min: 0
		max: 23
		step: 1
	#    mode: box
	  alarm_weekday_minutes:
		name: Minutes
		icon: mdi:timer
	#    initial: 0
		min: 0
		max: 59
		step: 1
	#    mode: box
	  alarm_weekend_hour:
		name: Hours
		icon: mdi:timer
	#    initial: 10
		min: 0
		max: 23
		step: 1
	#    mode: box
	  alarm_weekend_minutes:
		name: Minutes
		icon: mdi:timer
	#    initial: 0
		min: 0
		max: 59
		step: 1     
	#    mode: box

	  alarm_summerafternoon_hour:
		name: Hours
		icon: mdi:timer
	#    initial: 8
		min: 0
		max: 23
		step: 1
	#    mode: box
	  alarm_summerafternoon_minutes:
		name: Minutes
		icon: mdi:timer
	#    initial: 0
		min: 0
		max: 59
		step: 1
	#    mode: box





	folder_watcher:
	  - folder: /config/webcam
		patterns:
		  - '*.jpg'
		  - '*.txt'


	# Optional
	group:
	  alarm:
		name: Alarm Clock
		entities:
		  - input_boolean.alarm_weekday_enabled
		  - sensor.alarm_weekday_time
		  - input_number.alarm_weekday_hour
		  - input_number.alarm_weekday_minutes
		  
		  - input_boolean.alarm_weekend_enabled
		  - sensor.alarm_weekend_time
		  - input_number.alarm_weekend_hour
		  - input_number.alarm_weekend_minutes
		  
		  - input_boolean.alarm_summerafternoon_enabled
		  - sensor.alarm_summerafternoon_time
		  - input_number.alarm_summerafternoon_hour
		  - input_number.alarm_summerafternoon_minutes
		  
		  - sensor.time

	# If not enabled elsewhere:
	  time:
		name: Time
		entities:
		  - time_date.time

	#=====================================================

	logger:
	  default: error
	#  default: debug
	  # logs:
	  #   homeassistant.components.http: debug
	  #   homeassistant.components.websocket_api: debug
	  
		