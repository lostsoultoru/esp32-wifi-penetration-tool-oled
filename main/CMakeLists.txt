idf_component_register(SRCS "attack_dos.c" "attack_method.c" "main.c" "attack_handshake.c" "attack_pmkid.c" "attack.c" "wifi_scan.c" "display_ui.c"
                    INCLUDE_DIRS .
                    PRIV_REQUIRES esp_driver_i2c esp_driver_gpio esp_event esp_timer esp_wifi
                                  wifi_controller webserver frame_analyzer wsl_bypasser
                                  hccapx_serializer pcap_serializer)
