# Lektion 3 - PowerShell nätverksinventering

## Mål

Efter lektionen ska du kunna:

- Hämta nätverksinformation
- Testa anslutningar
- Skanna ett subnät
- Spara resultat till CSV
- Förstå uppgift 2

---

# Del 1 - Utforska nätverket

## Nätverkskort

```powershell
Get-NetAdapter
```

Visar:
- nätverkskort
- status
- MAC-adresser

---

## IP-konfiguration

```powershell
Get-NetIPConfiguration
```

Visar:
- IP-adress
- gateway
- DNS-servrar

---

## Grannar på nätverket

```powershell
Get-NetNeighbor
```

Visar:
- IP-adresser
- MAC-adresser
- enheter datorn känner till

---

## DNS-uppslag

```powershell
Resolve-DnsName google.com
```

Översätter:

google.com -> IP-adress

---

## Aktiva anslutningar

```powershell
Get-NetTCPConnection
```

Visar öppna anslutningar.

---

# Del 2 - Bygg första verktyget

```powershell
function Test-Server {

    param(
        [string]$server
    )

    if(Test-Connection $server -Count 1 -Quiet){

        Write-Host "$server online"

    }
    else{

        Write-Host "$server offline"

    }

}

Test-Server google.com
```

Testa:

- google.com
- github.com
- localhost
- ett påhittat namn

---

# Del 3 - Bygg nätverksskanner

```powershell
1..254 | ForEach-Object {

    $ip = "192.168.50.$_"

    if(Test-Connection $ip -Count 1 -Quiet){

        Write-Host "$ip online"

    }

}
```

Vad händer?

1..254
↓
Skapa IP-adresser
↓
Pinga
↓
Skriv ut svar

---

# Del 4 - Spara till CSV

```powershell
1..254 | ForEach-Object {

    $ip = "192.168.50.$_"

    if(Test-Connection $ip -Count 1 -Quiet){

        [PSCustomObject]@{

            IP = $ip

        }

    }

} | Export-Csv devices.csv -NoTypeInformation
```

Nu skapas:

devices.csv

---

# Del 5 - Lägg till hostname

```powershell
1..254 | ForEach-Object {

    $ip = "192.168.50.$_"

    if(Test-Connection $ip -Count 1 -Quiet){

        $hostname = try{

            (Resolve-DnsName $ip -ErrorAction Stop).NameHost

        }
        catch{

            "Unknown"

        }

        [PSCustomObject]@{

            IP = $ip
            Hostname = $hostname

        }

    }

} | Export-Csv inventory.csv -NoTypeInformation
```

---

# Projekt - Uppgift 2

Bygg ett nätverksinventeringsverktyg.

## Krav

- Skanna subnät
- Identifiera enheter
- Spara CSV
- Använd funktioner
- Felhantering

## Bättre

- Portskanning
- Baslinjer
- Schemaläggning
- Larm
- Discord webhook

---

# Extra demo

```powershell
Test-NetConnection google.com -Port 443
```

Fråga:

Varför vill vi veta vilka portar som är öppna?
