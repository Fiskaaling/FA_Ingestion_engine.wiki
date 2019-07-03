# Viðger .xml dátur við SBE Data Processing
Í Ingestion Engine (Undir CTD) er eitt script í viðger .xml fílarinir við uppsetanini í er lýst í næstu sektión. Hettar skripti koyrur bara á linux (enn), og fyri at fáa tað at koyra skal wine og SBE data processing installerast. Setup til SBE er á
***
`/Gransking/Tól/Seabird_SBE25plus_CTD/SBE25plus_original_info/Software/SeasoftV2.3.0-b20.exe`
***
Installera SBE á vanligu path:
***
`C:/Program Files (x86)/Sea-Bird/`
***
Harafturat skal mappan sum er á ingestion engine:
***
`FA_ingestion_engine/Ingestion/CTD/Settings`
***
kopierast inn á innstalatiónsmappuna hjá SBE:
***
`C:/Program Files (x86)/Sea-Bird/SBEDataProcessing-Win32/`
***
Um nøkur uppsetan verður broytt, er týdningarmikið at eisini dagføra ingestion engine og committa broytingarnar.