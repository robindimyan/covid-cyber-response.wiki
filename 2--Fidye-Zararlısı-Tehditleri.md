# Giriş
Bu sayfada sağlık sektörünü hedeflemiş veya hedefleme ihtimali bulunan başta fidye zararlıları olmak üzere her türlü tehdit hakkında tespit yöntemleri ve diğer ayrıntılar paylaşılacaktır.

## Ryuk Fidye Zararlısı
**Yaygın Enfeksiyon Yolu:**  Oltalama saldırısı -> Trickbot/Emotet Trojan zararlıları -> Manuel enfekte etme

| Aktivite | Event Id | ATT&CK ID | Aşama |
|---|---|---|---|
| Registry **Run** anahtarı altında **svchos** isminde bir girdi **yaratır** | [4657](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4657) | [T1060](https://attack.mitre.org/techniques/T1060/)| Ransomware |
| **cmd.exe** Prosesini **/C REG ADD "HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" /v "svchos" /t REG_SZ /d "C:\ZARARLI\DOSYANIN\YOLU" /f** parametreleriyle **çalıştırır** | [4688](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | [T1059](https://attack.mitre.org/techniques/T1059/)| Ransomware |

**Ryuk Olaya Müdahale Kiti:** [ryuk-response.ps1](https://github.com/robindimyan/covid-cyber-response/blob/master/scripts/ryuk-response.ps1)

**Aldığı Aksiyonlar:**
 * Run\svchos key'inin değerini al
 * Orada yazan konumdan zararlıyı masaüstüne .malware uzantısıyla taşı
 * Run\svchos key'ini sil
 * Bilgisayara reboot at

***

## Netwalker Fidye Zararlısı
**Yaygın Enfeksiyon Yolu:** Password Spraying -> Ele geçirilen hesaplar ile oltalama

| Aktivite | Event Id | ATT&CK ID | Aşama |
|---|---|---|---|
| **WScript** veya **cscript.exe** **%TEMP%** altında **.exe** uzantılı bir dosya **yaratır** | [4656](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4656) | [T1140](https://attack.mitre.org/techniques/T1140/)| Dropper |
| **WScript** veya **cscript.exe** **%TEMP%** altında **.exe** uzantılı bir dosya **çalıştırır** | [4688](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | [T1106](https://attack.mitre.org/techniques/T1106/)| Dropper |
| **Path bilgisi %TEMP%** olan bir işlem **HKLM\Software** veya **HKCU\Software** altında bir anahtar değer ikilisi **yaratır** | [4657](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4657) | N/A | Ransomware |

**Netwalker Olaya Müdahale Kiti:** [netwalker-response.ps1](https://github.com/robindimyan/covid-cyber-response/blob/master/scripts/netwalker-response.ps1)

**Aldığı Aksiyonlar:**
 * Pathinde %TEMP% geçen prosesleri bul
 * Bulduğun tüm prosesleri durdur
 * Zararlıyı bulunduğu konumdan masaüstüne .malware uzantısıyla taşı

***

## Trickbot Trojan Zararlısı
**Yaygın Enfeksiyon Yolu:**  Oltalama saldırısı veya MS17-010 (Eternal Blue)

| Aktivite | Event Id | ATT&CK ID | Aşama |
|---|---|---|---|
| **%Application Data%** dizini altında Dll dosyalarını **yaratır** | [4656](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4656) | [T1140](https://attack.mitre.org/techniques/T1140/)| Trojan |
| **Scheduled Task** altına kendisini **ekler** | [4698](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4698) | [T1053](https://attack.mitre.org/techniques/T1053/)| Trojan |
| **Powershell** ve **sc.exe** yardımıyla **Windows Defender** servisini **durdurmaya** çalışır | [4688](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | [T1089](https://attack.mitre.org/techniques/T1089/)| Trojan |

**Trickbot Olaya Müdahale Kiti:** [trickbot-response.ps1](https://github.com/robindimyan/covid-cyber-response/blob/master/scripts/trickbot-response.ps1)

**Aldığı Aksiyonlar:**
 * Pathinde %Application Data% dizini geçcen Scheduled Task'i bul
 * Taskin pathine git ve dosyayi masaustune .malware uzantisiyla tasi
 * Scheduled Task'i kaldir
 * Bilgisayara reboot at

***

## Sodinokibi Fidye Zararlısı
**Yaygın Enfeksiyon Yolu:**  Oltalama saldırısı, CVE-2019-11510 (Pulse VPN), CVE-2019-2725 (Oracle WebLogic), CVE-2019-19781 (Citrix)

| Aktivite | Event Id | ATT&CK ID | Aşama |
|---|---|---|---|
| Şifrelediği dizinlerin içerisinde **[a-z0-9]+-readme.txt** isminde fidye notu dosyalarını **yaratır** | [4656](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4656) | - | Ransomware |
| **Powershell** vasıtasıyla Shadow Copy dosyalarını siler | [4688](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | - | Ransomware |
| **Vssadmin.exe** ve **Bcdedit.exe** vasıtasıyla Shadow Copy dosyalarını siler | [4688](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | - | Ransomware |

***

## MSIL/n2019cov Fidye Zararlısı
**Yaygın Enfeksiyon Yolu:**  Oltalama saldırısı

| Aktivite | Event Id | ATT&CK ID | Aşama |
|---|---|---|---|
| **AppData\Local** dizini altında **çalıştırılabilir uzantılı** bir dosya **yaratır** | [4656](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4656) | - | Ransomware |
| Registry **Run** anahtarı altında **2019nCoV** isminde bir girdi **yaratır** | [4657](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4657) | [T1060](https://attack.mitre.org/techniques/T1060/) | Ransomware |
| **Startup** dizini altında **.lnk** uzantılı bir dosya **yaratır** | [4656](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4656) | [T1060](https://attack.mitre.org/techniques/T1060/) | Ransomware |

**N2019CoV Olaya Müdahale Kiti:** [n2019cov-response.ps1](https://github.com/robindimyan/covid-cyber-response/blob/master/scripts/n2019cov-response.ps1)

**Aldığı Aksiyonlar:**
 * Run\2019nCoV keyinin degerini al
 * O pathe git, dosyayi oradan al ve masaustune .malware uzantısıyla tasi
 * Run\2019nCoV keyini sil
 * Bilgisayara reboot at

***

## Sorena Fidye Zararlısı
**Yaygın Enfeksiyon Yolu:**  Oltalama saldırısı

| Aktivite | Event Id | ATT&CK ID | Aşama |
|---|---|---|---|
| Şifrelediği dizinlerin içerisinde **unlock_all_files.txt** isminde fidye notu dosyalarını **yaratır** | [4656](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4656) | - | Ransomware |
| **taskkill.exe** vasıtasıyla **sqlservr.exe** ve **sqlceip.exe** işlemlerini **kapatır** | [4688](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) | - | Ransomware |

***