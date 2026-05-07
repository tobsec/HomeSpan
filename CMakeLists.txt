file(GLOB HOMESPAN_SRCS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/src/extras/*.cpp"
)

idf_component_register(
    SRCS ${HOMESPAN_SRCS}
    INCLUDE_DIRS
        "${CMAKE_CURRENT_SOURCE_DIR}/src"
        "${CMAKE_CURRENT_SOURCE_DIR}/src/src/extras"
    REQUIRES
        espressif__arduino-esp32
        esp_wifi
        esp_event
        esp_netif
        nvs_flash
        mbedtls
        app_update
)

target_compile_options(${COMPONENT_LIB} PRIVATE
    -Wno-error=format
    -Wno-format
    -Wno-error=missing-field-initializers
    -Wno-missing-field-initializers
    -Wno-error=parentheses
    -Wno-error=cpp
)
