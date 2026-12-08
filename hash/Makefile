CXX = g++
CXXFLAGS = -std=c++17 -Wall -Wextra -O2
TARGET = hash
SRC = hash.cpp

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(SRC)
	$(CXX) $(CXXFLAGS) $(SRC) -o $(TARGET) -lcryptopp

clean:
	rm -f $(TARGET) *.o
