Welcome to the CMAP-NPMRDS-PostgreSQL-Import wiki!
This outlines the process used to import National Performance Measurement Research Data Set (NPMRDS) tables into a PostgreSQL database.  A separate geography file and look up table are provided to display data.  Documentation will forthcoming in the process to import into PostgreSQL.


The first section of code:
`set search_path to npmrds;--set search path`
`discard Temp;--discard all temp tables`

`declare @v_mon, @v_year, @v_year_shp, @v_quarter, @v_qy, @v_table1, @leap, @v_table, @mon, @cast, @v_table3, @v_county1;`
`declare @v_holiday1, @v_holiday2, @v_holiday3, @v_holiday4;`

`--************SET VARIABLES************************`

`set @v_state = 'Illinois';`
`set @v_mon = 5;--Set Month`
`set @v_year = '2016';--Set Year of data input file`
`set @v_year_shp = '2015'; --Set Year of Shapefile Release`
`set @v_quarter = '4';--Set Quarter of Shapefile Release`

`set @v_qy = 'dist_q'+@v_quarter+@v_year_shp;--Set distance field`
`set @v_table1 = 'il_tmc_dist';--set distance table name`
`set @leap = cast (@v_year as integer);--Cast year as integer for leap year calculation`
