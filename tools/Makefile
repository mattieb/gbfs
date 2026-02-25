CC      = gcc
CFLAGS  = -Wall -O2

TOOLS   = gbfs lsgbfs insgbfs ungbfs padbin bin2s

.PHONY: all clean

all: $(TOOLS)

$(TOOLS): %: %.c
	$(CC) $(CFLAGS) $< -o $@

clean:
	rm -f $(TOOLS)

