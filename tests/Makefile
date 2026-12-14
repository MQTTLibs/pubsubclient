SRC_PATH=./src
OUT_PATH=./bin
TEST_SRC=$(wildcard ${SRC_PATH}/*_spec.cpp)
TEST_BIN= $(TEST_SRC:${SRC_PATH}/%.cpp=${OUT_PATH}/%)
VPATH=${SRC_PATH}
SHIM_FILES=${SRC_PATH}/lib/*.cpp
PSC_FILE=../src/PubSubClient.cpp
CC=g++
CFLAGS=-I${SRC_PATH}/lib -I../src

.PHONY: all clean test
all: $(TEST_BIN)

${OUT_PATH}/%: ${SRC_PATH}/%.cpp ${PSC_FILE} ${SHIM_FILES} $(wildcard ${SRC_PATH}/lib/*.h ../src/*.h)
	mkdir -p ${OUT_PATH}
	${CC} ${CFLAGS} $(filter %.cpp,$^) -o $@

clean:
	@rm -rf ${OUT_PATH}

test: all
	@bin/connect_spec
	@bin/publish_spec
	@bin/receive_spec
	@bin/subscribe_spec
	@bin/keepalive_spec
