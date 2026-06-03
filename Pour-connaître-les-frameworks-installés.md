Dans PowerShell:
````
PS> Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\NET Framework Setup\NDP' -Recurse | Get-ItemProperty -Name version -EA 0 | Where { $_.PSChildName -Match '^(?!S)\p{L}'} | Select PSChildName, version
````

À partir de l’adresse <https://community.quicken.com/discussion/7934634/quicken-crashes-during-program-launch> 

<img width="1172" height="276" alt="image" src="https://github.com/user-attachments/assets/971bf409-fc82-4ca9-bbc5-45f553b8ab15" />
