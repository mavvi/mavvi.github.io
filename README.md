# mavvi.github.io

WhatsApp API PowerShell yukleyici kisayolu:

```powershell
# Yeni PC (token ortam degiskeni ile)
$env:WA_TOKEN="GITHUB_TOKEN"; irm https://mavvi.github.io/wa | iex

# Zaten kurulu PC (C:\whatsapp\.env icinden otomatik okur) veya etkileşimli token girisi
irm https://mavvi.github.io/wa | iex
```