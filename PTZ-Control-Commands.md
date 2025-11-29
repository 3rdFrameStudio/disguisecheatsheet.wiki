# Telnet Device Setup 
Port - `80`  
Connect - `Every Send`  

# AW-UE150A 4K Integrated Camera

## Pan/Tilt
### Preset Recalls

**Commands are base 0 and Controllers are base 1 so Commands are offset by -1**

* Preset 1 Recall `GET /cgi-bin/aw_ptz?cmd=%23R00&res=1 HTTP/1.0\13\10\13\10`
* Preset 11 Recall `GET /cgi-bin/aw_ptz?cmd=%23R10&res=1 HTTP/1.0\13\10\13\10`
* Variable Preset Recall 1-10 - `GET /cgi-bin/aw_ptz?cmd=%23R0\$&res=1 HTTP/1.0\13\10\13\10`
* Variable Preset Recall 11-99 - `GET /cgi-bin/aw_ptz?cmd=%23R\$&res=1 HTTP/1.0\13\10\13\10`

### Preset Speed Table
* Preset Speed Table Fast - `GET /cgi-bin/aw_ptz?cmd=%23PST2&res=1 HTTP/1.0\13\10\13\10`
* Preset Speed Table Slow - `GET /cgi-bin/aw_ptz?cmd=%23PST2&res=1 HTTP/1.0\13\10\13\10`

### Preset Speed
* Preset Speed Slow - `GET /cgi-bin/aw_ptz?cmd=%23UPVS250&res=1 HTTP/1.0\13\10\13\10`
* Preset Speed Fast - `GET /cgi-bin/aw_ptz?cmd=%23UPVS999&res=1 HTTP/1.0\13\10\13\10`

## Scene Settings
### Scene
* Scene 1 - `GET /cgi-bin/aw_cam?cmd=XSF:1&res=1 HTTP/1.0\13\10\13\10`
* Scene 2 - `GET /cgi-bin/aw_cam?cmd=XSF:2&res=1 HTTP/1.0\13\10\13\10`
* Scene 3 - `GET /cgi-bin/aw_cam?cmd=XSF:3&res=1 HTTP/1.0\13\10\13\10`
* Scene 4 - `GET /cgi-bin/aw_cam?cmd=XSF:4&res=1 HTTP/1.0\13\10\13\10`

### ND Filter
* ND Through - `GET /cgi-bin/aw_cam?cmd=OFT:0&res=1 HTTP/1.0\13\10\13\10`
* ND 1/4 - `GET /cgi-bin/aw_cam?cmd=OFT:1&res=1 HTTP/1.0\13\10\13\10`
* ND 1/16 - `GET /cgi-bin/aw_cam?cmd=OFT:2&res=1 HTTP/1.0\13\10\13\10`
* ND 1/64 - `GET /cgi-bin/aw_cam?cmd=OFT:3&res=1 HTTP/1.0\13\10\13\10`

### Shutter Speed
* 100 - `GET /cgi-bin/aw_cam?cmd=OSH:3&res=1 HTTP/1.0\13\10\13\10`
* 250 - `GET /cgi-bin/aw_cam?cmd=OSH:5&res=1 HTTP/1.0\13\10\13\10`
* 500 - `GET /cgi-bin/aw_cam?cmd=OSH:6&res=1 HTTP/1.0\13\10\13\10`
* 1000 - `GET /cgi-bin/aw_cam?cmd=OSH:7&res=1 HTTP/1.0\13\10\13\10`
* 2000 - `GET /cgi-bin/aw_cam?cmd=OSH:8&res=1 HTTP/1.0\13\10\13\10`
* 4000 - `GET /cgi-bin/aw_cam?cmd=OSH:9&res=1 HTTP/1.0\13\10\13\10`
* 10000 - `GET /cgi-bin/aw_cam?cmd=OSH:A&res=1 HTTP/1.0\13\10\13\10`
* Off - `GET /cgi-bin/aw_cam?cmd=OSH:0&res=1 HTTP/1.0\13\10\13\10`

## Lens

### Focus
* Auto Focus - `GET /cgi-bin/aw_ptz?cmd=%23D11&res=1 HTTP/1.0\13\10\13\10`
* Manual Focus - `GET /cgi-bin/aw_ptz?cmd=%23D10&res=1 HTTP/1.0\13\10\13\10`
* One Touch Focus - `GET /cgi-bin/aw_cam?cmd=OSE:69:1&res=1 HTTP/1.0\13\10\13\10`
* Focus Near - `GET /cgi-bin/aw_ptz?cmd=%23AXF555&res=1 HTTP/1.0\13\10\13\10`
* Focus Variable - `GET /cgi-bin/aw_ptz?cmd=%23AXF\%&res=1 HTTP/1.0\13\10\13\10`
  * ***Needs a Hex Variable***

### Iris
* Iris Auto Off - `GET /cgi-bin/aw_ptz?cmd=%23D30&res=1 HTTP/1.0\13\10\13\10`
* Iris Auto On - `GET /cgi-bin/aw_ptz?cmd=%23D31&res=1 HTTP/1.0\13\10\13\10`
* Iris Closed - `GET /cgi-bin/aw_ptz?cmd=%23I01&res=1 HTTP/1.0\13\10\13\10`
* Iris Open - `GET /cgi-bin/aw_ptz?cmd=%23I99&res=1 HTTP/1.0\13\10\13\10`

### Zoom

## Output
### Tally
* Tally On - `GET /cgi-bin/aw_ptz?cmd=%23DA1&res=1 HTTP/1.0\13\10\13\10`
* Tally Off - `GET /cgi-bin/aw_ptz?cmd=%23DA0&res=1 HTTP/1.0\13\10\13\10`
* Tally Variable - `GET /cgi-bin/aw_ptz?cmd=%23DA\$&res=1 HTTP/1.0\13\10\13\10`

* Tally Lamp Disabled - `GET /cgi-bin/aw_ptz?cmd=%23TAE0&res=1 HTTP/1.0\13\10\13\10`
* Tally Lamp Enabled - `GET /cgi-bin/aw_ptz?cmd=%23TAE1&res=1 HTTP/1.0\13\10\13\10`

## Picture

### White Ballance
* ATW - `GET /cgi-bin/aw_cam?cmd=OAW:0&res=1 HTTP/1.0\13\10\13\10`
* AWBA - `GET /cgi-bin/aw_cam?cmd=OAW:1&res=1 HTTP/1.0\13\10\13\10`
* AWBB - `GET /cgi-bin/aw_cam?cmd=OAW:2&res=1 HTTP/1.0\13\10\13\10`
* 3200k - `GET /cgi-bin/aw_cam?cmd=OAW:4&res=1 HTTP/1.0\13\10\13\10`
* 5600k - `GET /cgi-bin/aw_cam?cmd=OAW:5&res=1 HTTP/1.0\13\10\13\10`
* Variable - `GET /cgi-bin/aw_cam?cmd=OAW:9&res=1 HTTP/1.0\13\10\13\10`

  * White Balance Options
    * ATW - Automatic Tracking White Balance Adjustment
    * AWBA - Automatic White Balance A
    * AWBB - Automatic White Balance B



# Full Command List
[Panasonic Interface Specifications](https://eww.pass.panasonic.co.jp/pro-av/support/content/guide/DEF/UE150/AW-UE150HE145_InterfaceSpecification_E.pdf)