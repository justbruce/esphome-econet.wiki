Available (detected) Data Points for HVAC systems.  Not all are currently implemented in esphome-econet.  

Any data point with a value (or value string) has been requested, and had a response received, on at least one system

(Floats with trailing zeros have had those zeros truncated slightly)


|Data Point Symbol| Type| Example Value| Example Value String| Data Point Expanded Name| Source Type| Source Address(es)| 
|-----------------|-----|------|-------------|-------------------------|-|-|
|2000TSET    | Float | "2.0000"| | Year 2000 Time Setting? | Econet Thermostat| 0x380|
|A2DCH000 | | | | Analog to Digital Ch 0?|
|A2DCH002  | | | | |
|A2DCH004  | | | | |
|A2DCH006  | | | | |
|A2DCHTMP  | | | | |
|A2DCHVOL  | | | | |
|A2D_VREF | Float | "0.0000" | | Analog to Digital Voltage Reference ?|
|ABCFMLIM | Float | "0.0000" | | |
|ACCDATIM  | | | | Accessory Date/Time ?|
|AECMMOTR | Enum Text | "1" | "Yes"| |
|AEXVENAB | Enum Text | "0" | "No" | |
|AGNCYTST  | | | | |
|AH__DATA  | | | | |
|AHUSWVER  | | | | Air Handler Software Version?|
|AHYDRONC  | | | | |
|AIRHANDL  | | | | |
|AIRH_FAN  | | | | |
|AIRHSTAT  | | | | |
|AIRSLTMR  | Float | "1800.0000"| | |
|ALARM_01  | | | | |
|ALARM_03  | | | | |
|ALARM_04  | | | | |
|ALARM_05  | | | | |
|ALARM_06  | | | | |
|ALARM_07  | | | | |
|ALARM_08  | | | | |
|ALARM_09  | | | | |
|ALARM_10  | | | | |
|ALARM_11  | | | | |
|ALARM_12  | | | | |
|ALARM_13  | | | | |
|ALARM_14  | | | | |
|ALARM_15  | | | | |
|ALARM_16  | | | | |
|ALARM_17  | | | | |
|ALARM_18  | | | | |
|ALARM_19  | | | | |
|ALARM_20  | | | | |
|ALARM_BC  | | | | |
|ALARMH01  | | | | |
|ALARMH02  | | | | |
|ALARMH03  | | | | |
|ALARMH04  | | | | |
|ALARMH05  | | | | |
|ALARMH06  | | | | |
|ALARMH07  | | | | |
|ALARMH08  | | | | |
|ALARMH09  | | | | |
|ALARMH10  | | | | |
|ALARMH11  | | | | |
|ALARMH12  | | | | |
|ALARMH13  | | | | |
|ALARMH14  | | | | |
|ALARMH15  | | | | |
|ALARMH16  | | | | |
|ALARMH17  | | | | |
|ALARMH18  | | | | |
|ALARMH20  | | | | |
|ALARMH21  | | | | |
|ALARMH22  | | | | |
|ALARMH23  | | | | |
|ALARMH24  | | | | |
|ALARMH25  | | | | |
|ALRMBEEP  | | | |Thermostat Alarm Beep On/Off|
|ANTICIPT | Float | "1.0000" | N/A | |
|ANT_TIME | Float | "0.0000" | N/A | |
|API_SRVR | TEXT | | " " | API Server?|
|AUXHLDOF  | | | | Auxiliary Hold Off Timer?|
|AUX_DEFR | Enum Text | "1" | "Yes" | Defrost with Aux Heat On/Off|
|AWAYMODE  | | | | |
|AWUPGURL | TEXT | | " " | |
|BACKGRND | Enum Text| "0" | | |
|BIOSCODE | | | | |
|BLWRWATT | Float | "568.2500" | N/A | Furnace/Air Handler Blower wattage
|BUZZFREQ | Float | "60000.0000" | N/A | Thermostat Buzzer Frequency (in milliHz??) |
|BYPASS2Z | Enum Text | "0" | "No" | |
|CANTENNA | Float | "0.0000" | N/A | |
|CAPCLAMP  | | | | |
|CAP_ADDR | Float | "85.0000" | N/A | |
|CI_COMPN  | | | | |
|CI_EMAIL  | | | | |
|CI__NAME  | | | | |
|CI_PHONE  | | | | |
|CLCAPAVG | Float | "0.0000" | N/A | Cooling Capacity Average?|
|CLCAPDAY | Float | "0.0000" | N/A | Cooling Capacity Daily Average?|
|CLIKFREQ | Float | "512.0000"| N/A | Thermostat Haptic Click Frequency|
|CLIMATET | Enum Text| "0" | "No" | |
|CLOSEDSP | Float | "0.0000" | N/A | |
|CLSD_CFM | Float | "0.0000" | N/A | |
|CLSETAVG | Float | "71.000" | N/A | Cooling Setpoint Average|
|CMP_TYPE | Enum Text | "4" | " " | Compressor Type | 
|COEFTABL  | | | | |
|COOLSETP  | | | | Cooling Set point|
|DA_AIRFL | Float | "400.0000" | N/A | |
|DA__TIME | Float | "604800.0000" | N/A | |
|DAMPTIMR | Float | "0.0000" | N/A | |
|DAMP_LIN | Enum Text | "0" | "No" | Damper Linear Yes/No ?|
|DES__CFM | Float | "0.0000" | N/A | Design Cubic Feet/minute? |
|DROPHICL | Float | "71.2500" | N/A | High Cooling Mode switch Upper Limit ?|
|DROPHIHT | Float | "68.7500" | N/A | High Heating Mode switch Upper Limit ?|
|DROPLOCL | Float | "70.7500" | N/A | Low Cooling Mode switch Upper Limit ?|
|DROPLOHT | Float | "69.2500" | N/A | Low Heating Mode switch Upper Limit ?|
|DHUMENAB | | | | Enable Dehumdification Yes/No |
|DHUMLTIM | Float | "0.0000" | N/A | |
|DHUM_OCL | | | | Dehumidification Over cooling Amount|
|DHUM_HYS | Float | "3.0000" | N/A | Dehumidification Hysteresis Amount |
|DHUMSPOS | Float | "0.0000" | N/A | |
|DISPUNIT  | | | | Thermostat Displayed Temperature Unit (C/F)|
|DMDLHOFF | Float | "0.7500" | N/A | |
|DST_ENAB | Enum Text | "1" | "Yes" | Daylight Savings Time Enable Yes/No|
|DST_DONE | Enum Text | "0" | "No" | Daylight Savings Time Period Complete Yes/No |
|DUCTAOFF | Enum Text | "0" | "Weekly" | |
|DUCTASES | Enum Text | "0" | "Wait" | |
|DUCTCHCK | Enum Text | "1" | "Yes" | Duct Check Enabled Yes/No |
|DUCTTIME | Float | "0.0000" | N/A | |
|ECOSYSTM  | | | | |
|ECM_CCFM  | | | | |
|ECM_RRPM  | | | | |
|ECM_STAT | Float | "0.0000" | N/A | ECM Status?|
|ECM_WATT | Float | "459.543519" | N/A | ECM Wattage?|
|EE_WRITE  | | | | |
|EEWINDEX | Float| "12.0000" | N/A | |
|EEWRITEB  | | | | |
|EEWTALLY | Float | "12.0000" | N/A | |
|EHEATAVG  | | | | |
|EHEATCMD  | | | | |
|EHEATCOM  | | | | |
|EHEATDAY  | | | | |
|EHEATDES  | | | | |
|EHSELECT  | | | | |
|ELEC_AVG  | | | | |
|ELECCNFG  | | | | |
|ELEC_DAY  | | | | |
|ELEC__KW | Float | "0.0000" | N/A | Electric Heat kW ?|
|ELECHEAT  | | | | |
|ELECSIZE  | | | | |
|ELEVATIN | Enum Text | "0" | "US, CN 0-2000"| System Elevation above MSL|
|ENABLEAK | Enum Text | "0" | "No" | Enable Leak Detection Yes/No ?|
|ENACSETP | Enum Text | "0" | "No" | Enable AC Setpoint Yes/No ?|
|ENERGYSC | Enum Text | "0" | "No" | |
|EOS_TEXT | Text | N/A | "Heat Pump - Heat->Lo Speed" | Equipment Utilization Chain On Screen Text |
|EQP_NAME | Text | N/A | "Thermostat" | Equipment Name |
|EXACTUAA | Float | "0.0000" | N/A | |
|EXACTUAL | Float | "96.0000" | N/A| ODu Expansion Valve Current Position| Outdoor Unit | 0x400, 0x600 |
|EXVSHOFF | Enum Text | "0" | "0" | |
|EXVSUPEA | Float | "0.0000" | N/A | |
|EXVSUPER | Float | "4.3200 " | N/A | Expansion Valve SuperHeat | Outdoor Unit | 0x400, 0x600 |
|F_CMDCFM  | | | | |
|F_ACTCFM  | | | | |
|F_MINRPM  | | | | |
|F_MAXRPM  | | | | |
|F_ACTRPM  | | | | |
|F_DFROST | Float | "0.0000" | N/A | |
|F_HT_ACT | Float | "0.0000" | N/A | |
|F_HT_CMD | Float | "0.0000" | N/A | |
|F_STAGE1 | Float | "1775.0000" | N/A | |
|F_STAGE2 | Float | "1850.0000" | N/A | |
|FAIRFLOW | Enum Text| "0" | "Comfort" | Furnace Airflow Preset|
|FAIRHADJ  | | | | |
|FAIRLADJ  | | | | |
|FANTIMER | Float | "0.0000" | N/A | |
|FAN_MODE  | | | | |
|FAUX1CFG  | | | | |
|FAUX1LOG  | | | | |
|FAUX2CFG  | | | | |
|FAUX2LOG  | | | | |
|FC_RFIXD | Float | "0.0000" | N/A | |
|FCHTBLOD | Float | "90.000" | N/A | |
|FCHTRISE | Float | "0.0000" | N/A | |
|FDORIENT | Enum Text| "0" | "Upflow" | Furnace Orientation|
|FILT_CFM | Float | "1015.0000" | N/A | Furnace Rated CFM?|
|FILT_CHG | Float | "0.0500" | N/A | |
|FILT_CHK | Enum Text | "1" | "Yes" | Filter Check Enabled Yes/No |
|FILTHOUR | Float | "9.0000" | N/A | |
|FILTTYPE | Enum Text | "0" | "Media" | Configured/Installed Filter Type| 
|FILTUSED | Float | "0.0000" | N/A | |
|FILT7005 | Float | "300.000" | N/A | |
|FIRST_DA | Float | "86.000" | N/A | |
|FIRSTIME  | | | | |
|FIXED_SP | Float | "0.0000" | N/A | |
|FLAMESNS | Float | "0.0000" | N/A | |
|FLASHERA  | | | | |
|FORCEOVR | Enum Text| "0" | "No" | | | |
|FORECAST  | | | | | | |
|FRNVERSN  | | | | | | |
|FURNAFUE  | | | | |
|FURNAL01  | | | | |
|FURNAL02  | | | | |
|FURNBLOD  | | | | |
|FURNCLMP    ENUMTXT     "100"       "or"
|FURNGFAN  | | | | |
|FURNLOCA | Enum Text| "0" | "United States" | Furnace (geographical) location| | |
|FURNOATL | Float | "25.0000" | |Furnace Outdoor Temp Probe Reading (If equipped) | |
|FURNTYPE | Enum Text | "0" | "2-Stg HW" | Furnace Type | | |
|GAS_RATE | Float | "1050.0000" | N/A | | Econet Thermostat | 0x380 |
|GAS_DALY  | | | | | | |
|GAS_TYPE | Enum Text | "0" | "Natural Gas" | Fuel Type (NG/LP)|Econet Thermostat | 0x380 |
|GAS_USED | Float | "15108.881836" | N/A| | | |
|HEATPUMP | Enum Text| "1" | "Yes"| Heat Pump in System Yes/No| Econet Thermostat| 0x380 |
|HEATSETP  | | | | | | |
|HEAT_MAX | Float | "90.0000" | N/A | Max Allowable Heating Temp| Econet Thermostat | 0x380|
|HEATSAVE | Float | "69.0000" | N/A | | Econet Thermostat | 0x380
|HEAT_SET | Float | "69.0000" | N/A | | Econet Thermostat | 0x380
|HEATVACA | Float | "65.0000" | N/A | Vacation Heating Setpoint | Econet Thermostat | 0x380|
|HFURNACE  | | | | | | |
|HHSELECT  | | | | | | |
|HICLTGRL  | | | | | | |
|HIHTTGRL  | | | | | | |
|HIGH__SP | Enum Text| "1" | "Yes" | | Econet Thermostat | 0x380 |
|HRVEXIST  | | | | | | |
|HRVSCHED  | | | | | | |
|HRV__SET  | | | | | | |
|HTCAPAVG | Float | "34.5525" | N/A | | Econet Thermostat | 0x380 |
|HTCAPDAY | Float | "36.2578" | N/A | | Econet Thermostat | 0x380 | 
|HTSETDAY | Float | "69.0000" | N/A | | Econet Thermostat | 0x380 |
|HTRENDTM | Float | "180.0000" | N/A | | Econet Thermostat | 0x380 |
|HTRENDEN | Enum Text | "1" | "Yes" | | | |
|HTRENDLV | | | | | | |
|HUMDCNFG | | | | | | |
|HUMDCTRL | | | | | | |
|HUMSMART | | | | | | |
|HUM_WFAN | | | | | | |
|HW_CLAMP | Float | "100.000" | N/A | | | |
|HWELMODF | Float | "0.0000" | N/A | | | |
|I2CERROR | Float | "183.0000" | N/A | No. of I2C Errors | | |
|ID__7005 | Float | "0.0000" | N/A | | | | 
|IDM_OUTP | Float | "0.0000" | N/A | | | |
|INDOORKW | | | | | | |
|INDUCERT | Float | "30.0000" | N/A | Inducer Motor Run time?| | |
|INSTANCE | | | | | | |
|IRTCMINS | | | | | | |
|ISTAKEND | Float | "16384.0000" | N/A | | | |
|ISTAKTOP | Float | "15360.0000" | N/A | | | |
|KWH_DALY | | | | | | |
|KWH_LIFE | Float | "5741.9634" | N/A | ODU Lifetime Running Hours  | | |
|LCDBLPER | Float | "500.0000" | N/A | | | |
|LCD__PWM | Float | "0.0000" | N/A | | | |
|LCDLOPWM | Float | "1.0000" | N/A | | | |
|LEAKTIME | Float | "21600.0000" | N/A | | | |
|LEAK_CNT | Float | "0.0000" | N/A | | | |
|LIMITOVR | Enum Text| "0" | "No" | | | |
|LINEARST | Enum Text| "0" | "Wait" | | | |
|LINE_OAT | Float | "0.0000" | N/A | | | |
|LLXCOUNT | Float | "0.0000" | N/A | | | |
|LLYCOUNT | Float | "0.0000" | N/A | | | |
|LOCASTAT | | | | | | |
|LOCLTGRL | | | | | | |
|LOHTTGRL | Float | "300.0000" | N/A | | | |
|LRXCOUNT | | | | | | |
|LRYCOUNT | | | | | | |
|LXCOUNTS | | | | | | |
|LYCOUNTS | | | | | | |
|MAIN_CNT | Float | "4829.0000" | N/A | | | |
|MAX_7005 | Float | "73.0571" | N/A | | | |
|MAX__RPM | | | | | | |
|MID__RPM | | | | | | |
|MF_TALLY | | | | | | |
|MIN_7005 | Float | "72.7675" | N/A | | | |
|MINONTMR | Float | "0.0000" | N/A | | | |
|MODE_TMR | Float | "0.0000" |  N/A | | | |
|MODELOCK | | | | | | |
|MODEOVER | Float | "0.0000" | N/A | | | |
|MODFCAPD | Float | "10.0000" | N/A | | | |
|MODFCAPH | Float | "2.0000" | N/A | | | |
|MODFCAPK | Float | "4.0000" | N/A | | | |
|MODFCAPP | Float | "0.5000" | N/A | | | |
|MODFERRC | Float | "2.0000" | N/A | | | |
|MODFOVRD | Enum Text | "0" | "No" | | | |
|MODFTEST | Enum Text | "0" | "Off" | | | |
|MODFTST2 | Enum Text | "0" | "Off" | | | |
|MODFTIME | Float | "30.0000" | N/A | | | |
|MODFTIMR | Float | "0.0000" | N/A | | | |
|MODFIFDT | Float | "0.0000" | N/A | | | |
|MOT_DATA | Float | "8199.0000" | N/A | | | |
|MOT_DIFF | Float | "0.5371" | N/A | | | |
|MOT_ENAB | Enum Text | "1" | "Yes" | | | |
|MOT_FILT | Float | "8200.3642" | N/A | | | |
|MOTDETCT | Float | "350.0000" | N/A | | | |
|NEXTCLSP | | | | | | |
|NEXTHTSP | | | | | | |
|NTC_K3_1 | | | | | | |
|NTC_K4_1 | | | | | | |
|NTC_K4_2 | | | | | | |
|OATSELCT | Enum Text | "1" | "Equipment"| | | |
|ODAIRADJ | Enum Text | "2" | "High" | | | |
|ODF_CRIT | | | | | | |
|ODF_MINR | | | | | | |
|ODFTCRIT | | | | | | |
|ODFTMINR | | | | | | |                            
|ODU22SPD | Enum Text | "0" | "Off" | | | |
|ODU_2SPD | Enum Text | "0" | "Off" | | | |
|ODUADDRS | Float | "1024" | N/A | Outdoor Unit Address | Econet Thermostat | 0x380 |
|ODU_AIRF | Float | "0.0000" | N/A | | | |
|ODUCCCAP | Float | "0.0000" | N/A | | | |
|ODUCLAMP | Float | "7000.0000" | N/A | Outdoor Unit RPM Limit | | |
|ODU_CCMD | Float | "0.0000" | N/A | | | |
|ODU_COIL | Float | "19.4687" | N/A | Outdoor Unit Coil Temperature| | |
|ODUCHCAP | Float | "50.000" | N/A | | | |
|ODUERRST | Float | "0.0000" | N/A | Outdoor Unit Error State ? | | |
|ODU_HCMD | Float | "50.000" | N/A | | | |
|ODU_CNFG | Enum Text | "1" | "Econet" | Outdoor Unit Econet/Non-Communicating | | |
|ODU_CRIT | Float | "0.0000" | N/A | | | |
|ODU_DEFR | Float | "1.0000" | N/A | Outdoor Unit Defrost Cycle Running Yes/No| Outdoor Unit | 0x400, 0x600 |
|ODUTCRIT | Float | "0.0000" | N/A | | | |
|ODU_HOLD | Enum Text| "0" | ""  | | | |
|ODU_HPAF | Float | "1045.0000" | N/A | | | |
|ODU_LOKD | Enum Text | "0" | "No" | | | |
|ODU_MINR | Float | "0.0000" | N/A | ODU Minimum Run Time | | |
|ODUTMINR | Float | "0.0000" | N/A | | | |
|ODULCS1C | | | | | | |
|ODULCS1H | | | | | | |
|ODULCS2C | | | | | | |
|ODULCS2H | | | | | | |
|ODULHS1C | | | | | | |
|ODULHS1H | | | | | | |
|ODULHS2C | | | | | | |
|ODULHS2H | | | | | | |
|ODU_LOKD | Enum Text | "0" | "No" | | | |
|ODUNCTYP | Enum Text | "4" | "AC" | | | |
|ODUNCSIZ | Float | "3.0000" | N/A | | | |
|ODUNCSTG | Enum Text | "2" | "2 stage" | | | | 
|ODU_NABA | Enum Text | "1" | "Yes" | | | | 
|ODU_OATL | Float | "10.000" | N/A | ODU Outside Air Temperature Lockout Value| | |
|ODUREADY | Enum Text | "1" | "Yes" | | | |
|ODU_SIZE | Float | "4.0000" || N/A | Outdoor Unit Size [in Tons] | Outdoor Unit | 0x400 |
|ODU_SNUM | Text | " " | N/A | | | |
|ODU_STOP | Float | "0.0000" | N/A | | | |
|ODUSWVER | | | | | | |
|ODU_TEST | Enum Text | "0" | "Off" | | | |
|ODUTEST2 | Enum Text | "0" | "Off" | | | |
|ODU_TIME | Float | "30.0000" | N/A | | | |
|ODU_TIMR | Float | "14.0000" | N/A | | | |
|ODU_TYPE | Float | "1.0000" | N/A | | Outdoor Unit | 0x400 |
|ODUVSADH | Float | "-535.0000" | N/A | | | |
|ODUVSADL | Float | "0.0000" | N/A | | | |
|ODUVSOUT | Float | "2708.9185" | N/A | | | |
|ODMHCAIR | Float | "1578.5000" | N/A | | | |
|ODMHHAIR | Float | "1578.5000" | N/A | | | |
|ODMLHAIR | Float | "990.0000" | N/A | | | |
|ODMLCAIR | Float | "990.0000" | N/A | | | |
|OPEN__SP | Float | "0.0000" | N/A | | | |
|PERSISTE | | | | | | |
|PERSISTS | | | | | | |
|PERSTNUM | Float | "0.000" | N/A | | | |
|PIXELS_X | Float | "34.000" | N/A | | | |
|PIXELS_Y | Float | "7.0000" | N/A | | | |
|POINTNUM | Float | "921.0000" | N/A | | | |
|POINTSTR | Float | "0.0000" | N/A | | | |
|PRGM_CRC | | | | | | |
|PRGM_END | | | | | | |
|PRGMSTRT | | | | | | |
|PRODDESC | Text | "Econet Smart Thermostat"| N/A | | | |
|PRODLOCA | Text | " " | N/A | | | |
|PRODMODN | | | | | | |
|PRODSERN | | | | | | |
|RAWT7005 | Float | "72.8834" | N/A | | | |
|REAIRFLT | Enum Text | "0" | "disabled"| | | |   
|REFRIGLK | Enum Text | "0" | "No" | | | |
|REHUMPAD | | | | | | |    
|RELHOFFS | | | | | | |
|RELH_OUT | Float | "0.0000" | N/A | | | |
|RELH_ODU | Float | "224.0000" | N/A | | | |
|REMOTAVG | Float | "200.0000" | N/A | | | |
|REUVLITE | | | | | | |
|REVVALVE | Enum Text | "0" | "B Type"| Reversing Valve Type (B/O) | | | 
|RGBBBACK | Float | "0.0000" | N/A | | | |
|RGBGBACK | Float | "0.0000" | N/A | | | |
|RGBRBACK | Float | "0.0000" | N/A | | | | 
|RH__CODE | Float | "0.0000" | N/A | | | |
|ROOMSNSE | Enum Text | "0" | "Internal" | | | | 
|RRAIRFLT | Float | "0.0000" | N/A | | | |
|RRHUMPAD | | | | | | |
|RRSERCAL | Float | "0.0000" | N/A | | | |
|RRUVLITE | | | | | | |
|RXCOUNTS | Float | "0.0000" | N/A | | | |
|SAMPCFM0 | | | | | | |
|SAMPCFM1 | | | | | | |
|SAMPCFM2 | | | | | | |
|SAMPCFM3 | | | | | | |
|SAMPCFM4 | | | | | | |
|SAMPCFM5 | | | | | | |
|SAMPCFM6 | | | | | | |
|SAMPCFM7 | | | | | | |
|SAMPCFM8 | | | | | | |
|SAMPCFM9 | | | | | | |
|SAMPLCLR | | | | | | |
|SAMP_SP0 | | | | | | |
|SAMP_SP1 | | | | | | |
|SAMP_SP2 | | | | | | |
|SAMP_SP3 | | | | | | |
|SAMP_SP4 | | | | | | |
|SAMP_SP5 | | | | | | |
|SAMP_SP6 | | | | | | |
|SAMP_SP7 | | | | | | |
|SAMP_SP8 | | | | | | |
|SAMP_SP9 | | | | | | |
|SCHEDULE | Enum Text | "0" | "No" | | | | 
|SCHEDULS | | | | | | |
|SCI6_BUS  Float | "0.0000" | N/A | | | |
|SCRNLOCK | | | | | | |
|SCRNTIMR | Float | "5659.0000" | N/A | | | |
|SCHEDOVF | | | | | | |
|SCHEDOVC | | | | | | |
|SCHEDOVH | | | | | | |
|SERIAL_N | | | | | | |
|SHUTDOWN | | | | | | |
|SPEEDCMD | Float | "1800.0000" | N/A | | | |
|SPEED_DG | Float | "20.0000" | N/A | | | |
|SPEED_IG | Float | "0.5000" | N/A | | | |
|SPEED_HG | Float | "2.0000" | N/A | | | |
|SPEED_KG | Float | "180.000" | N/A | | | |
|SPEED_PG | Float | "0.5000" | N/A | | | |
|SP_AVAIL | | | | | | |
|SP_CALC | Float |  "0.0000" | N/A | | | | 
|SPT__AVG | Float | "69.000" | N/A | | | |
|SPT__DAY | Float | "68.7916" | N/A | | | |
|SRMINUTE | Float | "214.0000" | N/A | | | |   
|SR_STATE | Float | "0.0000" | N/A | | | |
|SRVR_URL | Text | N/A | " " | | | |
|STAT_FAN | | | | | | |
|STAT_INS | Float | "0.0000" | N/A | | | |
|STATHEAT | Enum text | "0" | "Both" | | | | 
|STATIC01 | Float | "0.0000" | N/A | | | |
|STATIC02 | Float | "0.0000" | N/A | | | |
|STATMODE | | | | | | |
|STATNFAN | | | | | | |
|STOPCOMM | | | | | | |
|STOPWIFI | | | | | | |
|SUCTTIME | Float | "120.0000" | N/A | | | |
|SW_VERSN | | | | | | |
|SYSLEARN | | | | | | |
|T1T2OFFS | | | | | | |
|T2_NOAVE | | | | | | |
|T2__SAVE | | | | | | |
|T4_NOAVE | | | | | | |
|T6_NOAVE | | | | | | |
|TCAPREGS | | | | | | |
|TCAP_SDA | | | | | | |
|TCONSTNT | Float | "1880.0000" | N/A | | | |
|TEST_SPC | Float | "1.591390" | N/A | | | |
|TEST_SPR | Float | "1.591390" | N/A | | | |
|TEMPCODE | Float | "0.0000" | N/A | | | |
|TEMPOFFS | | | | | | |
|TEMPTIMR | Float | "30000.0000" | N/A | | | 0x380 |
|TEMPYPOS | Float | "136.0000" | N/A | | | |
|TEMP_AVE | Float | "3072.0000" | N/A | | | |
|TEMP_LAT | Float | "0.0000" | N/A | | | |
|TEMP_RAT | Float | "0.0000" | N/A | | | |
|TEMP_SMD | Float | "3.400" | N/A | | | |
|TEMP_WIT | Float | "0.0000" | N/A | | | |
|TESTSCRN | Float | "0.0000" | N/A | | | |
|TEXPTIME | Float | "1800.0000" | N/A | | | |
|TOUCHCNT | Float | "309.0000" | N/A | | | |
|TRIPHICL | Float | "72.0000" | N/A | | | |
|TRIPLOCL | | | | | | |
|TRIPHIHT | | | | | | |
|TRIPLOHT | | | | | | |
|T_OFF_K1 | | | | | | |
|T_OFF_K2 | | | | | | |
|T_OFF_K3 | | | | | | |
|T_RUNING | Float | "-3.892509" | N/A | | | |
|T_SECOND | Float | "1880.0000" | N/A | | | |
|ULXCOUNT | | | | | | |
|ULYCOUNT | | | | | | |
|URXCOUNT | | | | | | |
|URYCOUNT | | | | | | |
|UTIL_CFG | | | | | | |
|UYCOUNTS | | | | | | |
|VACAEMON | Float | "2.0000" | N/A | | | |
|VACAENAB | | | | | | |
|VACA_FAN | | | | | | |
|VACANETB | Enum Text| "1" | "Yes"  | | | | 
|VACASMON | Float | "2.0000" | N/A | | | |
|VSODUCAP | Float | "53.0000" | N/A | | | |
|WEATHER | Enum Text | "9" | "Cloudy Night"  | | | | 
|WEATH_BS | | | | Weather Byte-stream| | |
|WIFIINST | | | | | | |
|WIFIWLAN | Float | "1.0000" | N/A | | | 0x380 |
|WIRELESS | Enum Text | "1" | "Yes" | | | 0x380 |
|WLSTATUS | | | | | | |
|WM_SETUP | Enum Text | "1" | "1 -state" | | | 0x380 |
|WX_RCVD | Float | "65535.0000" | N/A | | | |
|W1_SPTTG | Float | "0.0000" | N/A | | | |
|W2_SPTTG | | | | | | |
|X1COUNTS | | | | | | |
|X2COUNTS | | | | | | |
|X_COUNTS | | | | | | |
|Y1COUNTS | | | | | | |
|Y1_SPTTG | | | | | | |
|Y2COUNTS | | | | | | |
|Y2_SPTTG | | | | | | |
|Y_COUNTS | | | | | | |
|Z1HERROR | | | | | | |
|Z1__NAME | | | | | | |
|Z1_NOISE | | | | | | |
|Z2CERROR | | | | | | |
|Z2CFMDSP | | | | | | |
|Z2DEMAND | | | | | | |
|Z2HERROR | | | | | | |
|Z2__NAME | | | | | | |
|Z2_NOISE | | | | | | |
|Z3CERROR | | | | | | |
|Z3CFMDSP | | | | | | |
|Z3DEMAND | | | | | | |
|Z3__NAME | | | | | | |
|Z3_NOISE | | | | | | |
|Z4CERROR | | | | | | |
|Z4CFMDSP | | | | | | |
|Z4DEMAND | | | | | | |
|Z4HERROR | | | | | | |
|Z4__NAME | | | | | | |
|Z4_NOISE | | | | | | |
|Z5CERROR | | | | | | |
|Z5CFMDSP | | | | | | |
|Z5DEMAND | | | | | | |
|Z5HERROR | | | | | | |
|Z5__NAME | | | | | | |
|Z5_NOISE | | | | | | |
|Z6CERROR | | | | | | |
|Z6CFMDSP | | | | | | |
|Z6DEMAND | | | | | | |
|Z6HERROR | | | | | | |
|Z6__NAME | | | | | | |
|Z6_NOISE | | | | | | |
|Z_BYPASS | | | | | | |
|ZHUM_AVG | | | | | | |
|ZN_ALARM | | | | | | |
|ZON1ENAB | | | | | | |
|ZON1HEAT | | | | | | |
|ZON1HUMD | | | | | | |
|ZON1_LIN | | | | | | |
|ZON1L_SP | | | | | | |
|ZON1SIZE | | | | | | |
|ZON1_SPT | | | | | | |
|ZON2COOL | | | | | | |
|ZON2ENAB | | | | | | |
|ZON2HEAT | | | | | | |
|ZON2HUMD | | | | | | |
|ZON2_LIN | | | | | | |
|ZON2L_SP | | | | | | |
|ZON2SIZE | | | | | | |
|ZON2_SPT | | | | | | |
|ZON3COOL | | | | | | |
|ZON3ENAB | | | | | | |
|ZON3HEAT | | | | | | |
|ZON3HUMD | | | | | | |
|ZON3_LIN | | | | | | |
|ZON3L_SP | | | | | | |
|ZON3SIZE | | | | | | |
|ZON3_SPT | | | | | | |
|ZON4COOL | | | | | | |
|ZON4ENAB | | | | | | |
|ZON4HEAT | | | | | | |
|ZON4HUMD | | | | | | |
|ZON4_LIN | | | | | | |
|ZON4L_SP | | | | | | |
|ZON4SIZE | | | | | | |
|ZON4_SPT | | | | | | |
|ZON5COOL | | | | | | |
|ZON5ENAB | | | | | | |
|ZON5HEAT | | | | | | |
|ZON5HUMD | | | | | | |
|ZON5_LIN | | | | | | |
|ZON5L_SP | | | | | | |
|ZON5SIZE | | | | | | |
|ZON5_SPT | | | | | | |
|ZON6COOL | | | | | | |
|ZON6ENAB | | | | | | |
|ZON6HEAT | | | | | | |
|ZON6HUMD | | | | | | |
|ZON6_LIN | | | | | | |
|ZON6L_SP | | | | | | |
|ZON6SIZE | | | | | | |
|ZON6_SPT | | | | | | |
|ZONE1MOD | | | | | | |
|ZONE1_SN | | | | | | |
|ZONE1_SP | | | | | | |
|ZONE1_SW | | | | | | |
|ZONE2MOD | | | | | | |
|ZONE2_SN | | | | | | |
|ZONE2_SP | | | | | | |
|ZONE2_SW | | | | | | |
|ZONE3_SP | | | | | | |
|ZONE4_SP | | | | | | |
|ZONE5_SP | | | | | | |
|ZONE6_SP | | | | | | |
|ZONE_ALL | | | | | | |
|ZONECHCK | | | | | | |
|ZONEENAB | | | | | | |
|ZONE_ERR | | | | | | |
|ZONESEND | | | | | | |
|ZSCHEDUL | | | | | | |