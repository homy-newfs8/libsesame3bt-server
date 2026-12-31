cmake_minimum_required(VERSION 3.16.0)

set(SESAME3BT_SERVER_DIR "${CMAKE_CURRENT_LIST_DIR}/../../lib/libsesame3bt-server")

idf_component_register(
	SRCS "${SESAME3BT_SERVER_DIR}/SesameServer.cpp"
	INCLUDE_DIRS ${SESAME3BT_SERVER_DIR})
