# Collection of HA templates

Please add additional templates to support the community.

## split HmIP-SWSD Smoke detector into binary sensors (by @ChristophCaina)
### Purpose of this task
by default, smoke-detectors and similar security devices are binary sensors that only have an "on" and "off" state.
The HmIP-SWSD is different, because it can provide different states - and therefore it will not be created as a binary sensor - and cannot use state_colors that have been added with HomeAssistant 2022.12.

The below Templates trying to solve that, by creating two binary_sensors.
One for the Smoke-Detector - and one for an additional option, since the HmIP-SWSD can also be used as an alarm device for intrusion detection systems.

The "Alarm Type" that is used as sensor value will be moved to an Sensor-Attribute.
But you can also use the sensor.......alarm_state directly to show the Alarm Type in your Dashboard

_Please note, that the provided entity names needs to be replaced and should match your installation_
```
#Smoke Detector Alarm
  - binary_sensor:
      - name: "Rauchwarnmelder Arbeitszimmer"
        unique_id: "rauchwarnmelder_arbeitszimmer"
        icon: >
          {% if states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') in ['idle_off', 'intrusion_alarm'] %}
            mdi:smoke-detector-variant
          {% elif states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') in ['primary_alarm','secondary_alarm'] %}
            mdi:smoke-detector-variant-alert
          {% endif %}
        device_class: smoke
        state: >
          {% if states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') in ['idle_off', 'intrusion_alarm'] %}
            off
          {% elif states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') in ['primary_alarm', 'secondary_alarm'] %}
            on
          {% endif %}
        availability: >
          {{ states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') not in ['unknown', 'unavailable', 'None'] }}
        attributes:
          Device State: >
            {% if is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'idle_off') %}
              Untätig
            {% elif is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'primary_alarm') %}
              Primärer Alarm - Rauch erkannt!
            {% elif is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'secondary_alarm') %}
              Sekundärer Alarm - durch anderen Rauchmelder ausgelöst
            {% endif %}

# Intrusion Alarm Device
  - binary_sensor:
      - name: "Einbruchsalarm Arbeitszimmer"
        unique_id: "intrusion_alarm_arbeitszimmer"
        icon: >
          {% if states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') in ['idle_off', 'secondary_alarm', 'primary_alarm'] %}
            mdi:shield
          {% elif is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'intrusion_alarm') %}
            mdi:shield-alert
          {% endif %}
        device_class: tamper
        state: >
          {% if states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') in ['idle_off', 'secondary_alarm, 'primary_alarm'] %}
            off
          {% elif is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'intrusion_alarm') %}
            on
          {% endif %}
        availability: >
          {{ states('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status') not in ['unknown', 'unavailable', 'None'] }}
        attributes:
          Device State: >
            {% if is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'idle_off') %}
              Untätig
            {% elif is_state('sensor.rauchwarnmelder_arbeitszimmer_smoke_detector_alarm_status', 'intrusion_alarm') %}
              Einbruch erkannt!
            {% endif %}
```
And here the new state colors can be seen:
1. default, device is idle:
![grafik](https://user-images.githubusercontent.com/26391061/207897642-190e3247-4393-4070-9795-07c872724c15.png)
![grafik](https://user-images.githubusercontent.com/26391061/207898138-21024608-4374-4178-a0f5-668a89cb69f5.png)

2. Active primary alarm (device has detected smoke)
![grafik](https://user-images.githubusercontent.com/26391061/207897738-c5bd3a3b-95d5-4b49-b256-899178a50250.png)
![grafik](https://user-images.githubusercontent.com/26391061/207898429-05b327e3-feaa-44c5-974a-2395248702b1.png)

3. Active secondary alarm (another device has detected smoke and triggered the alarm on this device)
![grafik](https://user-images.githubusercontent.com/26391061/207898359-6007db3a-c3b9-40d1-803a-e00cc2ec1495.png)
![grafik](https://user-images.githubusercontent.com/26391061/207898458-220af3fe-5a6b-4431-a593-e4a6d6082d8c.png)

4. Active intrusion alarm (device is connected into the security options from homematic)
![grafik](https://user-images.githubusercontent.com/26391061/207898688-ca8a2e0e-f928-4043-a93e-a761fd16c50f.png)
![grafik](https://user-images.githubusercontent.com/26391061/207899012-ae087aa2-a06e-476e-a082-9aa3312ab2c1.png)


