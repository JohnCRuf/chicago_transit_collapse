SHELL=bash
include ../../shell_functions.make
# DEFINITIONS
Data = 00 

all:  $(foreach n, $(Data), ../output/il_od_main_JT$(n)_2022.csv)
include ../../generic.make

../output/il_od_main_%.csv: | ../output ../temp
	curl -L https://lehd.ces.census.gov/data/lodes/LODES8/il/od/il_od_main_$*.csv.gz -o ../temp/il_od_main_$*.csv.gz
	gunzip -c ../temp/il_od_main_$*.csv.gz > $@

