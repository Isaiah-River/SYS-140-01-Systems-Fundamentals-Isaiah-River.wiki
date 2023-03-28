For todays lab we familiarized ourselves working with scripts and working in windows powershell. We began by running the command Get-Command *file* to get a list of functions and cmdlets that have just the word "file" in them. After this we created a textfile with our name and use the command Get-Filehash [directory] to get its SHA256 Hash. After this we used the command test-path [directory] to test whether the file was there, and took a snippet proving it working when we deleted the file. After this we created a very basic script using the command get-date, and saved it as a powershell1 file (.ps1). We run this command using the location of the script. We then created a script to scrape links from google.com using the following:
script:$SiteAdress = "http://google.com"
$HttpContent = Invoke-WebRequest -URI $SiteAdress
$HttpContent.Links | Foreach {$_.href }
We then modified the script to first use apple.com, and afterwards we included the lines:
param ([string]$a)
script:$SiteAdress = $a
This allowed us to use scrape sites by inputting their address through windows powershell.