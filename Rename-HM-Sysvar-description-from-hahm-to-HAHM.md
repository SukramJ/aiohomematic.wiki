Run this script (Program and Connections --> Test script) in your CCU to rename markers from `hahm` to `HAHM`:


`!- Suchen und Ersetzen in SysVar-Beschreibungen`
`string sSuchen   = "hahm";`
`string sErsetzen = "HAHM";`

`string sSV_ID;`
`foreach(sSV_ID, dom.GetObject(ID_SYSTEM_VARIABLES).EnumIDs()) {`
  `object oSV = dom.GetObject(sSV_ID);`
  `string sBeschreibung = oSV.DPInfo();`
  `if (sBeschreibung.Contains(sSuchen)) {`
    `sBeschreibung = sBeschreibung.Replace(sSuchen, sErsetzen);`
    `oSV.DPInfo(sBeschreibung);`
    `WriteLine(oSV.Name() #" | "# sSuchen #" ersetzt durch: "# sErsetzen);`
  `}`
`}`