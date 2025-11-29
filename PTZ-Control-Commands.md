# Telnet Device Setup 
Port - `80`  
Connect - `Every Send`  

# AW-UE150A 4K Integrated Camera

## Preset 
### Preset Recalls
Preset 1 Recall `GET /cgi-bin/aw_ptz?cmd=%23R00&res=1 HTTP/1.0\13\10\13\10`  
Preset 11 Recall `GET /cgi-bin/aw_ptz?cmd=%23R10&res=1 HTTP/1.0\13\10\13\10`  
Variable Preset Recall 1-10 - `GET /cgi-bin/aw_ptz?cmd=%23R0\$&res=1 HTTP/1.0\13\10\13\10`  
Variable Preset Recall 11-99 - `GET /cgi-bin/aw_ptz?cmd=%23R\$&res=1 HTTP/1.0\13\10\13\10`  

Commands are base 0 and Controllers are base 1 so Commands are offset by -1

### Preset Speed Table
Preset Speed Table Fast - `GET /cgi-bin/aw_ptz?cmd=%23PST2&res=1 HTTP/1.0\13\10\13\10`  
Preset Speed Table Slow - `GET /cgi-bin/aw_ptz?cmd=%23PST2&res=1 HTTP/1.0\13\10\13\10`  

### Preset Speed
Preset Speed Slow - `GET /cgi-bin/aw_ptz?cmd=%23UPVS250&res=1 HTTP/1.0\13\10\13\10`  
Preset Speed Fast - `GET /cgi-bin/aw_ptz?cmd=%23UPVS999&res=1 HTTP/1.0\13\10\13\10`  


## ND Filter
ND Through - `GET /cgi-bin/aw_cam?cmd=OFT:0&res=1 HTTP/1.0\13\10\13\10`  
ND 1/4 - `GET /cgi-bin/aw_cam?cmd=OFT:1&res=1 HTTP/1.0\13\10\13\10`  
ND 1/16 - `GET /cgi-bin/aw_cam?cmd=OFT:2&res=1 HTTP/1.0\13\10\13\10`  
ND 1/64 - `GET /cgi-bin/aw_cam?cmd=OFT:3&res=1 HTTP/1.0\13\10\13\10` 

## Focus  
Auto Focus - `GET /cgi-bin/aw_ptz?cmd=%23D11&res=1 HTTP/1.0\13\10\13\10`  
Manual Focus - `GET /cgi-bin/aw_ptz?cmd=%23D10&res=1 HTTP/1.0\13\10\13\10`  
One Touch Focus - `GET /cgi-bin/aw_cam?cmd=OSE:69:1&res=1 HTTP/1.0\13\10\13\10`  
Focus Near - `GET /cgi-bin/aw_ptz?cmd=%23AXF555&res=1 HTTP/1.0\13\10\13\10`  
Focus Variable - `GET /cgi-bin/aw_ptz?cmd=%23AXF\%&res=1 HTTP/1.0\13\10\13\10`  
*Needs a Hex Variable  

## Tally 
Tally Off - `GET /cgi-bin/aw_ptz?cmd=%23TAA&res=0 HTTP/1.0\13\10\13\10`  
Tally On - `GET /cgi-bin/aw_ptz?cmd=%23TAA&res=1 HTTP/1.0\13\10\13\10`  

Tally Lamp Disabled - `GET /cgi-bin/aw_ptz?cmd=%23LMP0&res=1 HTTP/1.0\13\10\13\10`  
Tally Lamp Enabled - `GET /cgi-bin/aw_ptz?cmd=%23LMP1&res=1 HTTP/1.0\13\10\13\10`  



# Full Command List
[Panasonic Interface Specifications](https://eww.pass.panasonic.co.jp/pro-av/support/content/guide/DEF/UE150/AW-UE150HE145_InterfaceSpecification_E.pdf)