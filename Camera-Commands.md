**This is a work in progress and feedback would be appreciated**

Send basic command to the camera over the WebUI's API or MQTT:

- API: Make a GET request to `/api/<camera-name>/<command>`
- MQTT: Publish a command to the topic `wyzebridge/<camera-name>/cmd`


Can be disabled with `DISABLE_CONTROL=True`.

Available commands:

| Command                                                           | Description                                         | Response                                                    |
| ----------------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------------------- |
| take_photo                                                        | Take a photo on the camera                          | 1 for success                                               |
| get_status_light                                                  | Get status light config                             | 1 = On, 2 = Off                                             |
| set_status_light_on                                               | Turn on status light                                | 1 for success                                               |
| set_status_light_off                                              | Turn off status light                               | 1 for success                                               |
| get_night_vision                                                  | Get night vision                                    | 1 = On, 2 = Off, 3 = Auto                                   |
| set_night_vision_on                                               | Turn on night vision                                | 1 for success                                               |
| set_night_vision_off                                              | Turn off night vision                               | 1 for success                                               |
| set_night_vision_auto                                             | Set night vision to auto                            | 1 for success                                               |
| get_irled_status                                                  | Get IR/LED status                                   | 1 = On/850nm long range IR, 2 = Off/940 nmm close range IR. |
| set_irled_on                                                      | Turn on IR/LED                                      | 1 for success                                               |
| set_irled_off                                                     | Turn off IR/LED                                     | 1 for success                                               |
| get_camera_time                                                   | Get current timestamp on the camera                 | unix timestamp                                              |
| set_camera_time                                                   | Set time on the camera using the bridge time        | 1 for success                                               |
| get_night_switch_condition                                        | Get condition for auto night vision                 | 1 = Dusk, 2 = Dark                                          |
| set_night_switch_dusk                                             | Set auto night to dusk                              | 1 for success                                               |
| set_night_switch_dark                                             | Set auto night to dark                              | 1 for success                                               |
| set_alarm_on                                                      | Turn on siren                                       | 1 for success                                               |
| set_alarm_off                                                     | Turn off siren                                      | 1 for success                                               |
| get_alarm_status                                                  | Get siren status                                    | (1,1) =  On, (2,2) = off                                    |
| set_rotary_up, set_rotary_down, set_rotary_left, set_rotary_right | Rotate camera (small movements)                       | empty response                                              |
| set_action_up, set_action_down, set_action_left, set_action_right | Rotate camera (max)                                   | 1 for success                                               |
| reset_rotation                                                    | reset rotation                                      | empty response                                              |
| get_motion_tagging                                                | get motion tagging config (green box around motion) | 1 = On, 2 = Off                                             |
| set_motion_tagging_on                                             | set motion tagging on                               | 1 for success                                               |
| set_motion_tagging_off                                            | set motion tagging off                              | 1 for success                                               |

