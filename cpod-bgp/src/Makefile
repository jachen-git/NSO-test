NCSC ?= $(NCS_DIR)/bin/ncsc

all: ../load-dir/cpod-bgp.fxs

../load-dir/cpod-bgp.fxs: yang/cpod-bgp.yang
	mkdir -p ../load-dir
	$(NCSC) -c -o $@ $<

clean:
	rm -f ../load-dir/cpod-bgp.fxs

.PHONY: all clean
