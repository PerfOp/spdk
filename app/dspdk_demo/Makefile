# #  SPDX-License-Identifier: BSD-3-Clause
# #  Copyright (C) 2015 Intel Corporation.
# #  All rights reserved.
# #

# include $(SPDK_ROOT_DIR)/mk/spdk.app_cxx.mk

PKG_CFLAGS := $(shell pkg-config --cflags spdlog)
PKG_LIBS := $(shell pkg-config --libs spdlog)

SPDK_ROOT_DIR := $(abspath $(CURDIR)/../..)
include $(SPDK_ROOT_DIR)/mk/spdk.common.mk

# C++
CXX = g++
CXXFLAGS = -std=c++17 -O2 -g # -fpermissive

#
CXXFLAGS += $(shell pkg-config --cflags libdpdk)
CXXFLAGS += -I$(SPDK_ROOT_DIR)/include
CXXFLAGS += -I$(SPDK_ROOT_DIR)/lib
CXXFLAGS += $(PKG_CFLAGS)

#
LDFLAGS = $(shell pkg-config --libs libdpdk)
LDFLAGS += -L$(SPDK_ROOT_DIR)/build/lib
LDFLAGS += -lspdk_util -lspdk_log -lspdk_env_dpdk -lspdk_json
LDFLAGS += $(PKG_LIBS)

#
APP = dspdk_demo

#
SRCS = dspdk_demo.cpp debug_utils.cpp time_helper.cpp args.cpp nic_worker.cpp eal_utils.cpp base_worker.cpp primary_worker.cpp

#
OBJS = $(SRCS:.cpp=.o)

all: $(APP)

$(APP): $(OBJS)
	$(CXX) -o $@ $^ $(LDFLAGS)

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS) $(APP)

.PHONY: all clean
