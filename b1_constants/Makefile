all: constants.txt

clean:
	@rm -f constants.txt
	@cd JPN && make clean
	@echo "all cleaned up !"

constants.txt:
ifneq ($(CNVERSION), JPN)
	$(error b1_constants supports JPN only (REGION=J), got CNVERSION=$(CNVERSION))
endif
	@cd JPN && make
	@cp JPN/$@ ./
