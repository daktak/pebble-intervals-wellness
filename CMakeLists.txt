cmake_minimum_required(VERSION 3.20)

find_package(PebbleSDK REQUIRED HINTS $ENV{PEBBLE_SDK})

project(pebble-intervals-wellness C)

pebble_app(SOURCES
  src/c/comm.c
  src/c/health.c
  src/c/main.c
  src/c/queue.c
  src/c/schedule.c
  src/c/ui.c
)

pebble_worker(SOURCES worker_src/c/worker.c)

pebble_js(SOURCES src/pkjs/index.js)
