My company has always struggled with creating DHCP Reservations and assigning Static IP's in Bluecat Address Manager (BAM).

This script solves that issue. It's pretty raw with very little error handling but works. If you are struggling with the same issue this will help or at least give you a place to start. I used the Proteus API (SOAP Calls) to write this script:

[Documentation](http://timlossev.com/attachments/Proteus_API_Guide_3.7.1.pdf)


[Link to Script](https://github.com/belmontdy/powershell/blob/master/Create-ProteusIP4Object.ps1)


Couple of things that I find that are poorly documented is What exactly the type of objects are that you deal with when using the Proteus API.


I struggled writing a Secure Authentication function but this is what I came up with. Little clunky but works...so...

`$credential = Get-Credential`

`$p1 = New-WebServiceProxy -Uri $ProteusAPIURL`

`$p1.CookieContainer = New-Object System.Net.CookieContainer`

`$p1.login($credential.UserName, ($credential.GetNetworkCredential()).Password)`

`$network = $p1.searchByObjectTypes("$Subnet", "IP4Network", 0, 999)`
