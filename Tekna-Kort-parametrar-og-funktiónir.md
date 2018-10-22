**Kravdir parametrar:**
* latmax
* latmin
* lonmin
* lonmax

**Ikki kravdir parametrar**
* landlitur, vanliga 'lightgray'
* title, setur tittul á korti
* dpi, vanliga 400
* savefig, goymur mynd á valda staðnum, við valda navninum. Minst til suffix (.png ella .jpg)

**Quiver Plot**
* quiver, teknar pílar ið eru definera í valda fílinum. Má innihalda kolonnir við lat, lon, u og v. 
* quiverf, teknar pílar ið eru definera í valda fílinum. Má innihalda kolonnir við lat, lon, u og v. Pílar við virði undur quiverf_threshold verða teknaðir við grønum, og pílar við virði yvir verða teknaðir við reyðum. 
* quiverf_threshold, velur nær pílarnir broyta lit. Vanliga 1 m/s
* quiverskala, velur støddina á pílunum, vanliga 0.001
* qkey, velur støddina á legend av pílinum og teknar hann




**Linjur**
* lin_fil, plottar linjur ímillum punktir ið eru í valda fílinum. Kolonnu headarin skal hava eitt lon og eitt lat virði.
* scatter_fil, teknar eitt scatterplot á punktunum ið eru í valda fílinum. Kolonnu headarin skal hava eitt lon og eitt lat virði. Um fílurin hevur eina legend kolonnu fáa prikkarnir hvør sín lit, og legend virði verður lagt afturat legend. 
* lin_farv, velur litin av næsta lin_fil
* lin_legend, velur label á næsta lin_fil

**Uppseting av kort**
* breiddarlinjur, velur tal av breiddarlinjum, og teknar tær
* longdarlinjur, velur tal av longdarlinjum, og teknar tær
* linjuSlag, velur slagi av longdar og breiddar linjum. Møguleikarnir eru, eingin, prikkut og heil. Vanligt heil
* suppress_ticks, velur um tal av metrum skal verða víst í breiddanum á kortinum. Vanligt False
* kortSkala, velur stødd á kort skala, og teknar tað.

**Botnkort**
* dybdarlinjur, teknar dybdarlinjur fra grid (td. depth_new_LG_smooth.tec)
* csv_dybdarkort, roknar grid fra csv fili har csv filurin hevur tryggjar kolonnir (lat, lon og d)
* btn_interpolation, vanliga nearest, kann eisini vera cubic og linear
* btn_track, vísur punktir har botnur er máldur upp
* btn_gridsize, velur tal av punktum í hvørja ætt tá botnurin verður interpoleraður, vanliga 1000
* btn_striku_hvor, velur longd ímillum countour linjur, skal verða int, vanliga 5[m]
