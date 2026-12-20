
.PHONY: all
.PHONY: debug
.PHONY: release
.PHONY: clean

all: ./debug/recma55 ./release/recma55

debug: ./debug/recma55

release: ./release/recma55

clean:
	rm -f ./debug/recma55* ./release/recma55*

./debug/recma55: ../../src/recma55.c
	mkdir -p ./debug
	gcc -Wall -std=c90 -pedantic-errors \
	-o ./debug/recma55 ../../src/recma55.c -lm

./release/recma55: ../../src/recma55.c
	mkdir -p ./release
	gcc -Wall -std=c90 -pedantic-errors -DNDEBUG \
	-o ./release/recma55 ../../src/recma55.c -lm
