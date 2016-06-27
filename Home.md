Welcome to the CMAP-NPMRDS-PostgreSQL-Import wiki!

This outlines the process used to import National Performance Measurement Research Data Set (NPMRDS) tables into a PostgreSQL database.  A separate geography file and look up table are provided to display data.  Documentation will forthcoming in the process to import into PostgreSQL.


The first set search path to the working schema (default is public) and discard all temporary tables.


    set search_path to npmrds;--set search path
    discard Temp;--discard all temp tables

Set variables for location interested in importing, the month and year of the data, the year and quarter of the shapefile release


    set @v_state = 'Illinois'; --State interested in
    set @v_mon = 5;--Set Month
    set @v_year = '2016';--Set Year of data input file
    set @v_year_shp = '2015'; --Set Year of Shapefile Release
    set @v_quarter = '4';--Set Quarter of Shapefile Release


Set variables based on shapefile and geographic files imported in the import geographic data code.


    set @v_qy = 'dist_q'+@v_quarter+@v_year_shp;--Set distance field
    set @v_table1 = 'il_tmc_dist';--set distance table name
    set @leap = cast (@v_year as integer);--Cast year as integer for leap year calculation
