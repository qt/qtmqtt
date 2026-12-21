# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: LicenseRef-Qt-Commercial OR BSD-3-Clause

cmake_minimum_required(VERSION 3.16)
project(mqttsubscriptions LANGUAGES CXX)

if(NOT DEFINED INSTALL_EXAMPLESDIR)
    set(INSTALL_EXAMPLESDIR "examples")
endif()

set(INSTALL_EXAMPLEDIR "${INSTALL_EXAMPLESDIR}/mqtt/subscriptions")

find_package(Qt6 REQUIRED COMPONENTS Core Gui Mqtt Network Widgets)

qt_standard_project_setup()

qt_add_executable(mqttsubscriptions
    main.cpp
    mainwindow.cpp mainwindow.h mainwindow.ui
    subscriptionwindow.cpp subscriptionwindow.h subscriptionwindow.ui
)

set_target_properties(mqttsubscriptions PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE TRUE
)

target_compile_definitions(mqttsubscriptions PUBLIC
    QT_DEPRECATED_WARNINGS
)

target_link_libraries(mqttsubscriptions PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Mqtt
    Qt6::Network
    Qt6::Widgets
)

install(TARGETS mqttsubscriptions
    RUNTIME DESTINATION "${INSTALL_EXAMPLEDIR}"
    BUNDLE DESTINATION "${INSTALL_EXAMPLEDIR}"
    LIBRARY DESTINATION "${INSTALL_EXAMPLEDIR}"
)
