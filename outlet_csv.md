## outlet.csv

<br>

The optional file `outlet.csv` records the selected variables within the outlets / withdrawals that are configured to be taken from the lake. Variables that can be configured to be output in the outlet files are outlined below.

### Single or combined outlet conditions

Users seeking to record the output water quality conditions must set `csv_outlet_fname` and/or `csv_overflow_fname`. By default one file will be created for each configured outlet/overflow appended with the name that was set.

The model can optionally combine all the output and overflowing water into a combined file, using the `csv_outlet_allinone` option. This may be used for looking at discharges to downstream rivers, for example.


<br>

### Configuration 

			  
       !-- Combined outlet file & overflow
              csv_outlet_allinone = .false.
              csv_outlet_fname = 'outlet_'
              csv_outlet_nvars = 4
              csv_outlet_vars = 'flow',           ! <--- ADD VARIABLES TO THIS LIST TO ADD THEM TO FILE
                                'temp',
             	  	        'salt',
                                'OXY_oxy',
              csv_ovrflw_fname = "overflow"


<br>

### Column options:

<TABLE>
<TR><TD COLSPAN=4>
</TD></TR>
<TR><TH> CLASS </TH><TH> NAME                  </TH><TH> UNITS     </TH><TH> DESCRIPTION            </TH></TR>
<TR><TD> var   </TD><TD>  flow                 </TD><TD>  m3/d     </TD><TD>  Outlet/overflow flow rate     </TD></TR>
<TR><TD> var   </TD><TD>  temp                 </TD><TD>  C        </TD><TD>  Outlet/overflow water temperature     </TD></TR>
<TR><TD> var   </TD><TD>  salt                 </TD><TD>  ppt      </TD><TD>  Outlet/overflow water salinity          </TD></TR>
<TR><TD> var   </TD><TD>  *AED_var1*            </TD><TD>  ...      </TD><TD>  Outlet/overflow water quality variable concentration         </TD></TR>
<TR><TD> var   </TD><TD>  *AED_var2*            </TD><TD>  ...      </TD><TD>  Outlet/overflow water quality variable concentration         </TD></TR>
<TR><TD> var   </TD><TD>  hbot                 </TD><TD>  m        </TD><TD>  Lower (bottom) height of withdrawal layer   </TD></TR>
<TR><TD> var   </TD><TD>  htop                 </TD><TD>  m        </TD><TD>  Upper (top) height of withdrawal layer </TD></TR>
<TR><TD> var   </TD><TD>  flbc                 </TD><TD>  -        </TD><TD>  Outflow draw volume (debug check)   </TD></TR>

</TABLE>

