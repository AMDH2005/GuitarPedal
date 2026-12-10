cmake_minimum_required(VERSION 3.22)
project(PedalAmp VERSION 0.1.0)
set(CMAKE_CXX_STANDARD 17)

add_subdirectory(external/JUCE)

juce_add_plugin(PedalAmp
    COMPANY_NAME "AMDH"
    PLUGIN_MANUFACTURER_CODE Abcd
    PLUGIN_CODE Pdl1
    FORMATS Standalone
    PRODUCT_NAME "PedalAmp"
    MICROPHONE_PERMISSION_ENABLED TRUE)

target_sources(PedalAmp PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginProcessor.h)

target_compile_definitions(PedalAmp PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0)

target_link_libraries(PedalAmp
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_warning_flags)