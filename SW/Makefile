# My makefile

# Name of the project - HAPCAN, MQTT, and Socket Gateway
PROJ_NAME=hmsg

# .c files
C_SOURCE=$(wildcard ./source/*.c)

# .h files
H_SOURCE=$(wildcard ./source/*.h)

# Object files
OBJ=$(subst .c,.o,$(subst source,objects,$(C_SOURCE)))

# Compiler and linker (can be overridden, e.g. by a cross build)
CC ?= gcc

# Flags for compiler; CFLAGS/CPPFLAGS/LDFLAGS from the environment are kept
CFLAGS ?= -g
CC_FLAGS = -c -pthread -Wall $(CPPFLAGS) $(CFLAGS)

LDLIBS = -lpaho-mqtt3c -pthread -ljson-c

# Command used at clean target
RM = rm -rf

#
# Compilation and linking
#
all: objFolder $(PROJ_NAME)

$(PROJ_NAME): $(OBJ)
	@ echo 'Building binary using GCC linker: $@'
	$(CC) $^ $(LDFLAGS) $(LDLIBS) -o $@
	@ echo 'Finished building binary: $@'
	@ echo ' '

./objects/%.o: ./source/%.c ./source/%.h
	@ echo 'Building target using GCC compiler: $<'
	$(CC) $< $(CC_FLAGS) -o $@
	@ echo ' '

./objects/main.o: ./source/main.c $(H_SOURCE)
	@ echo 'Building target using GCC compiler: $<'
	$(CC) $< $(CC_FLAGS) -o $@
	@ echo ' '

objFolder:
	@ mkdir -p objects

clean:
	@ $(RM) ./objects/*.o $(PROJ_NAME) *~
	@ rmdir objects

.PHONY: all clean
