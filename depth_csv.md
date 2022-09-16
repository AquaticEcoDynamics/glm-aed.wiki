<br>

## *depth_specific*.csv (e.g. WQ_5.csv)

<br>

Optional csv time-series files for recording the conditions at a given lake depth can be configured. Variables that can be configured to be output in these files are outlined below.

<br>

### Depth from bottom or depth from surface

Users seeking to record the output conditions can configure the output level/layer to be either the depth below the surface or height above the bottom (default), using the `csv_point_frombot` flag. 


<br>

### Configuration 

Add the follow entries to the [`&output` block](https://aquatic.science.uwa.edu.au/research/models/GLM/configuration.html#tab6) in `glm3.nml`. Note that, the frequency of the output to the csv file will depend upon the parameter `nsave`.

		 !-- Depth specific outputs
		    csv_point_nlevs = 2
		    csv_point_fname = 'WQ_' 
	            csv_point_at    = 5,30    !<-- Two files will be produced for 5m and 30m heights from bottom 
		    csv_point_nvars = 7
		    csv_point_vars  = 'temp', 'salt','OXY_oxy','SIL_rsi','NIT_amm','NIT_nit','PHS_frp'			  


<br>

### Column options:

<TABLE>
<TR><TD COLSPAN=4>
</TD></TR>
<TR><TH> CLASS </TH><TH> NAME                  </TH><TH> UNITS     </TH><TH> DESCRIPTION            </TH></TR>
<TR><TD> var   </TD><TD>  temp                 </TD><TD>  C        </TD><TD>  Water temperature at specified depth/height     </TD></TR>
<TR><TD> var   </TD><TD>  salt                 </TD><TD>  ppt      </TD><TD>  Water salinity at specified depth/height           </TD></TR>
<TR><TD> var   </TD><TD>  *AED_var1*            </TD><TD>  ...      </TD><TD>  Water quality variable concentration at specified depth/height        </TD></TR>
<TR><TD> var   </TD><TD>  *AED_var2*            </TD><TD>  ...      </TD><TD>  Water quality variable concentration at specified depth/height        </TD></TR>

</TABLE>

<br>
