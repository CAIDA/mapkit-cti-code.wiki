# Welcome to the mapkit-cti-code wiki!
Main developer and researcher: Alexander Gamero-Garrido (GitHub:@gamero email:gamero@alum.mit.edu)

Contributors: Esteban Carisimo, Vishwesh Rege, Alistair King, Shuai Hao, Bradley Huffaker, Amogh Dhamdhere, Alex C. Snoeren and Alberto Dainotti

This project was awarded Best Dataset at the Passive and Active Measurement Conference (PAM 2022).

## Python version and packages:
### Python Version 
2.7.15+
### Packages to install 
*** pip install py-radix 

*** pip install json_lines
 
*** pip install numpy

### Virtual environment (recommended):
virtualenv /path/to/directory/
cd /path/to/directory/
source bin/activate

## Data inputs
CAIDA all-paths file

CAIDA AS-relationships (serial 1) file

https://www.caida.org/data/as-relationships/ has both of the above files

Netacuity geolocation license (or, alternatively, produce CTI using MaxMind free instead, CTI-MaxMind directory)

## Scripts and instructions

### Pre-processing
-- Netacuity/MaxMind Prefix-to-country and ASN-to-country mappings 

-- Delegation files Prefix-to-country and ASN-to-country mappings 

-- AS Nationality assignments 

Delegation files:

Delegation Altogether, for 20190701:
python download_delegation_files.py 2019 07

python generate_dd.py -f dd_and_bd/delegated-combined-extended-20190701 | sort -t "|" -k1,1 -k2,2n > dd_and_bd/20190701_dd.txt

python generate_bd.py -f dd_and_bd/20190701_dd.txt -b /data/routing/routeviews-prefix2as/2019/07/routeviews-rv2-20190701-1200.pfx2as.gz > /project/mapkit/agamerog/country_asn_analysis/dd_and_bd/20190701_bd.txt

python bd_snapshot.py 20190701

Geolocation files:
./as-to-geo.py -p netacq-edge -o ./pfxgeo -m http://data.caida.org/datasets/routing/routeviews-prefix2as/2020/01/routeviews-rv2-20200101-1200.pfx2as.gz; gunzip pfxgeo/pfx-to-country.2020-07-01.gz

*OR ./as-to-geo.py -p maxmind -o ./pfxgeo -m http://data.caida.org/datasets/routing/routeviews-prefix2as/2020/01/routeviews-rv2-20200101-1200.pfx2as.gz; gunzip pfxgeo/pfx-to-country.2020-07-01.maxmind.gz*

Single Country BGP AS-Path Files:
python save_paths_to_file_single_country.py country False False snapshot > logs/transit/country.savepaths.snapshot.txt 2>&1

## CTI
Produces the Country-Level Transit Influence metric

"country" refers to the ISO-2 letter country code (e.g., 'VE' for Venezuela)

"snapshot" refers to the BGP snapshot's month, e.g., 20190101

python overtime_standalone_cti.py country False False snapshot > logs/transit/country.snapshot.txt 2>&1

python overtime_aspath_asrank.py country False False snapshot > logs/transit/country.snapshot.txt 2>&1