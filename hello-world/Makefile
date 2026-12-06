
CC ?= gcc
CFLAGS ?= -Wall

all: hello

hello: hello.c
	$(CC) $(CFLAGS) hello.c -o hello

install:
	install -d $(DESTDIR)/usr/bin
	install -m 0755 hello $(DESTDIR)/usr/bin/hello

clean:
	rm -f hello

