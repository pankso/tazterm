CC      ?= gcc
CFLAGS  ?= -O2 -g -Wall -Wextra
CFLAGS  += $(shell pkg-config --cflags gtk+-3.0 vte-2.91)
LIBS    := $(shell pkg-config --libs gtk+-3.0 vte-2.91)

# Hardening, also on top of the distro flags (cook.conf, dpkg): stack
# canaries, checked libc calls, read-only GOT. CPPFLAGS and LDFLAGS
# from the environment are used too (they used to be ignored).
CFLAGS  += -fstack-protector-strong
ifeq ($(findstring _FORTIFY_SOURCE,$(CPPFLAGS) $(CFLAGS)),)
CPPFLAGS += -D_FORTIFY_SOURCE=2
endif
LDFLAGS += -Wl,-z,relro,-z,now

PREFIX  ?= /usr
BINDIR  ?= $(PREFIX)/bin
DATADIR ?= $(PREFIX)/share

GETTEXT_PACKAGE ?= tazterm
LOCALEDIR ?= $(PREFIX)/share/locale
CFLAGS  += -DGETTEXT_PACKAGE=\"$(GETTEXT_PACKAGE)\" -DLOCALEDIR=\"$(LOCALEDIR)\"

OBJS = main.o tazterm-window.o tazterm-term.o tazterm-config.o tazterm-split.o tazterm-ai.o \
       tazterm-blocks.o \
       tazterm-ctl.o tazterm-keys.o

all: tazterm

tazterm: $(OBJS)
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $(OBJS) $(LIBS)

$(OBJS): $(wildcard *.h)

%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) -c -o $@ $<

clean:
	rm -f tazterm $(OBJS)

install: tazterm
	install -Dm755 tazterm $(DESTDIR)$(BINDIR)/tazterm

.PHONY: all clean install
