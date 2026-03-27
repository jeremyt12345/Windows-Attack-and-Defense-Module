# Windows-Attack-and-Defense-Module
Kerberoasting


Kerberoasting is a cyberattack technique targeting the Kerberos authentication protocol in Active Directory (AD) environments. The attack exploits service tickets, which are encrypted using keys derived from account passwords, to extract credentials and perform offline brute-force attacks. This allows attackers to gain unauthorized access to service accounts, often leading to privilege escalation within a network.

An attacker with access to an AD user account requests service tickets for accounts with Service Principal Names (SPNs). These tickets are encrypted using the service account's password-derived key. The attacker then extracts the tickets and performs offline brute-force attacks to crack the passwords. Once cracked, the attacker can impersonate the service account and escalate privileges.



In this module Im first acting as the attacker and defender. First I'm to remote into the AD enviroment run Reubus then saving that to a txt file then from the windows enviroment transfer that file to the Kali Linux enviorment. Once I get to the enviorment I was to then run Hascat and crack the encryption and get the password. Then as the defender I would check the Event Viewer to see the account that was attacked. Simply put. 


Running Rubeus via Powershell
<img width="946" height="810" alt="image" src="https://github.com/user-attachments/assets/3e77f9e3-5cb1-4185-b90d-84c94475b4f7" />


Passing the file to the other machine via Powershell

<img width="1003" height="714" alt="image" src="https://github.com/user-attachments/assets/fd05b586-daca-4f26-86a1-1e8757793cdf" />

Adding characters to the txt file so it is recognized

<img width="1386" height="667" alt="image" src="https://github.com/user-attachments/assets/dcce9c17-0fa9-4fe7-9867-01e5b3be2f59" />



Using hashcat on the linux enviorment 

<img width="1912" height="914" alt="image" src="https://github.com/user-attachments/assets/39e03558-66a8-4cda-a4b8-6804ea2cdd00" />



Ciphering through the encryption for the password


<img width="902" height="694" alt="image" src="https://github.com/user-attachments/assets/103e65a4-17fd-4a18-be2c-d0d17712f432" />



RDPing into Windows enviorment 

<img width="1912" height="914" alt="image" src="https://github.com/user-attachments/assets/78a71664-74af-41a2-8156-b1297767cc76" />


Locating in Event Viewer using event 4768

<img width="1408" height="885" alt="image" src="https://github.com/user-attachments/assets/fad6b8d6-895e-47c6-9cce-9e49f2936318" />










