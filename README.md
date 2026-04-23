Currently only the Notebooks are uploaded as there is a size issue to upload the data files.

The data can be found here: https://drive.google.com/file/d/1LWjGwHfO4NWYuaHkcVxo1PKoYU9IcbWa/view?usp=drive_link
Please request acccess to have access to all the data files. 

The File structure is arranged such that 
1. data/original - has the 6 files used from 6 data sources as listed below:
- Main- https://data.cityofnewyork.us/Environment/Air-Quality/c3uy-2p5r/data_preview
- Tabular
- https://data.cityofnewyork.us/Transportation/Automated-Traffic-Volume-Counts/7ym2-wayt/data_preview
- https://data.cityofnewyork.us/Transportation/Traffic-Volume-Counts-Historical-/btm5-ppia/data_preview
- https://data.cityofnewyork.us/Transportation/Vehicle-Classification-Counts-2011-2024-/96ay-ea4r/data_preview
- https://data.cityofnewyork.us/City-Government/New-York-City-Population-By-Neighborhood-Tabulatio/swpk-hqdp/data_preview
- Geospatial- https://data.cityofnewyork.us/City-Government/2020-Neighborhood-Tabulation-Areas-NTAs-/9nt8-h7nd/data_preview

2. data/input - this is the merged files which has air and traffic related columns

3. data/cleaned_file- This data needs to be feature engineered and cleaned to prepare for visualization. This clean files are stored here

Currently the file paths used are absolute and hence would need to be changed as per your file system.

4. notebook folder has the notebooks where the code is run
- notebook/merge
- notebook/clean
- noteboook/visualize

When the code is run please run it in the same order

