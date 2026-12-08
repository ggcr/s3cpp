SHELL = bash

os := $(shell uname -s)

ifeq ($(os),Linux)
so_ext = .so
NPROC := $(shell nproc)
CPP_RPATH = -Wl,-rpath,'$$ORIGIN/awscpp-deps'
BENCHMARK_CFLAGS = $(shell pkg-config --cflags benchmark 2>/dev/null)
BENCHMARK_LIBS = $(shell pkg-config --libs benchmark 2>/dev/null || echo "-lbenchmark -lpthread")
endif
ifeq ($(os),Darwin)
so_ext = .dylib
NPROC := $(shell sysctl -n hw.ncpu)
CPP_RPATH =
BENCHMARK_CFLAGS = -I$(shell brew --prefix google-benchmark)/include
BENCHMARK_LIBS = -L$(shell brew --prefix google-benchmark)/lib -lbenchmark
endif

CXX ?= c++

BUILD_DIR := build
IMPLEMENTATIONS_INC := $(BUILD_DIR)/implementations.inc

GO_LIB := $(BUILD_DIR)/libgo$(so_ext)
CPP_LIB := $(BUILD_DIR)/libawscpp$(so_ext)
RUST_LIB := $(BUILD_DIR)/librust$(so_ext)
S3CPP_LIB := $(BUILD_DIR)/libs3cpp$(so_ext)
S3CPP_STATIC := ../build-release/lib/libs3cpp.a
S3CPP_SOURCES := $(wildcard ../src/s3cpp/*) ../CMakeLists.txt

all: $(GO_LIB) $(CPP_LIB) $(RUST_LIB) $(S3CPP_LIB) $(IMPLEMENTATIONS_INC)

$(BUILD_DIR):
	mkdir -p $@

$(GO_LIB): | $(BUILD_DIR)
	cd ./aws-sdk-go-v2 && go build -buildmode=c-shared -o ../$(BUILD_DIR)/libgo$(so_ext) .

# Lazily evaluated so Homebrew is only queried when libawscpp actually needs building
AWS_SDK_CPP_PREFIX = $(shell brew --prefix aws-sdk-cpp)
AWS_SDK_CPP_DEPS = aws-sdk-cpp $(shell brew deps aws-sdk-cpp)
AWS_SDK_CPP_INCLUDES = $(foreach dep,$(AWS_SDK_CPP_DEPS),-I$(shell brew --prefix $(dep))/include)

$(CPP_LIB): | $(BUILD_DIR)
	$(CXX) -std=c++23 -shared -fPIC \
		$(AWS_SDK_CPP_INCLUDES) \
		aws-sdk-cpp/task.cpp \
		-o $@ \
		-L$(AWS_SDK_CPP_PREFIX)/lib \
		$(CPP_RPATH) \
		-laws-cpp-sdk-s3 -laws-cpp-sdk-core

$(RUST_LIB): | $(BUILD_DIR)
	cargo build --release --manifest-path ./aws-sdk-rust/Cargo.toml
	mv ./aws-sdk-rust/target/release/librust$(so_ext) $(BUILD_DIR)/.

$(S3CPP_STATIC): $(S3CPP_SOURCES)
	cmake -S .. -B ../build-release -DCMAKE_BUILD_TYPE=Release -DCMAKE_POSITION_INDEPENDENT_CODE=ON -DS3CPP_BUILD_TESTS=OFF
	cmake --build ../build-release --target s3cpplib -j$(NPROC)

$(S3CPP_LIB): s3cpp/task.cpp $(S3CPP_STATIC) | $(BUILD_DIR)
	$(CXX) -std=c++23 -shared -fPIC -I../src s3cpp/task.cpp -o $@ \
		$(S3CPP_STATIC) $(shell pkg-config --libs libcurl libcrypto)

$(IMPLEMENTATIONS_INC): $(GO_LIB) $(CPP_LIB) $(RUST_LIB) $(S3CPP_LIB) | $(BUILD_DIR)
	printf '"./%s",\n' $(GO_LIB) $(CPP_LIB) $(RUST_LIB) $(S3CPP_LIB) > $@

BENCH_ARGS ?=

bench: $(IMPLEMENTATIONS_INC) $(GO_LIB) $(CPP_LIB) $(RUST_LIB) $(S3CPP_LIB) $(S3CPP_STATIC) | $(BUILD_DIR)
	$(CXX) -std=c++23 -I../src benchmark.cpp -o $(BUILD_DIR)/bench \
		$(BENCHMARK_CFLAGS) \
		$(S3CPP_STATIC) $(BENCHMARK_LIBS) $(shell pkg-config --libs libcurl libcrypto)
	./$(BUILD_DIR)/bench $(BENCH_ARGS)

test: $(IMPLEMENTATIONS_INC) $(GO_LIB) $(CPP_LIB) $(RUST_LIB) $(S3CPP_LIB) $(S3CPP_STATIC) | $(BUILD_DIR)
	$(CXX) -std=c++23 -I../src test.cpp -o $(BUILD_DIR)/test \
		$(S3CPP_STATIC) $(shell pkg-config --libs libcurl libcrypto)
	./$(BUILD_DIR)/test

.PHONY: all clean aws-sdk-cpp bench test
aws-sdk-cpp: $(CPP_LIB)

clean:
	rm -rf $(BUILD_DIR)
	rm -rf ./aws-sdk-rust/target
