



```bash
$ hostname -I
192.168.240.129 

# para buscar eth0, ens33, el que nos salga lo ponemos en arp-scan
$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:c2:83:d3 brd ff:ff:ff:ff:ff:ff
    inet 192.168.240.129/24 brd 192.168.240.255 scope global dynamic noprefixroute eth0
       valid_lft 1266sec preferred_lft 1266sec
    inet6 fe80::8fd2:52a4:6346:e06f/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever


# lanza una consola en modo root
$ sudo -i
[sudo] password for kali: 
(root㉿kali)-[~]


(root㉿kali)-[~] arp-scan -I ens33 --localnet
# Si no estamos en modo root, nos lanzará: You don't have permission to perform this capture on that device (socket: Operation not permitted)


# en mi caso
(root㉿kali)-[~] arp-scan -I eth0 --localnet


# se utiliza para ver a que organizaciones pertenecen las MAC, para falsificar direcciones MAC...
$ macchanger -l  
Misc MACs:
Num    MAC        Vendor
---    ---        ------
0000 - 00:00:00 - XEROX CORPORATION
0001 - 00:00:01 - XEROX CORPORATION
0002 - 00:00:02 - XEROX CORPORATION
0003 - 00:00:03 - XEROX CORPORATION
0004 - 00:00:04 - XEROX CORPORATION
0005 - 00:00:05 - XEROX CORPORATION
0006 - 00:00:06 - XEROX CORPORATION
0007 - 00:00:07 - XEROX CORPORATION
0008 - 00:00:08 - XEROX CORPORATION
0009 - 00:00:09 - XEROX CORPORATION
0010 - 00:00:0a - OMRON TATEISI ELECTRONICS CO.
0011 - 00:00:0b - MATRIX CORPORATION
0012 - 00:00:0c - CISCO SYSTEMS, INC.
0013 - 00:00:0d - FIBRONICS LTD.
0014 - 00:00:0e - FUJITSU LIMITED
0015 - 00:00:0f - NEXT, INC.
0016 - 00:00:10 - SYTEK INC.
...


$ macchanger -l | grep "00:0c:29"
3086 - 00:0c:29 - VMware, Inc.

```

[[hostname]]

[[arp-scan]]


```bash

$ cd maquinas

$ cd Facil 

$ mkdir Darkhole2

$ cd Darkhole2


$ which mkt                              
mkt () {
        mkdir {nmap,content,exploits}
}


# crea los directorios
$ mkt

$ cd nmap

```


``` bash

$ ping -c 1 192.168.240.1   
PING 192.168.240.1 (192.168.240.1) 56(84) bytes of data.
64 bytes from 192.168.240.1: icmp_seq=1 ttl=64 time=0.188 ms

--- 192.168.240.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.188/0.188/0.188/0.000 ms



$ ping -c 1 192.168.240.2 
PING 192.168.240.2 (192.168.240.2) 56(84) bytes of data.
64 bytes from 192.168.240.2: icmp_seq=1 ttl=128 time=0.387 ms

--- 192.168.240.2 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.387/0.387/0.387/0.000 ms


$ ping -c 1 192.168.240.128  -R
PING 192.168.240.128 (192.168.240.128) 56(124) bytes of data.
64 bytes from 192.168.240.128: icmp_seq=1 ttl=64 time=0.421 ms
RR:     192.168.240.129
        192.168.240.128
        192.168.240.128
        192.168.240.129

--- 192.168.240.128 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.421/0.421/0.421/0.000 ms


$ nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 192.168.240.128 -oG allPorts
Host discovery disabled (-Pn). All addresses will be marked 'up' and scan times may be slower.
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-27 05:27 EDT
Initiating ARP Ping Scan at 05:27
Scanning 192.168.240.128 [1 port]
Completed ARP Ping Scan at 05:27, 0.08s elapsed (1 total hosts)
Initiating SYN Stealth Scan at 05:27
Scanning 192.168.240.128 [65535 ports]
Discovered open port 80/tcp on 192.168.240.128
Discovered open port 22/tcp on 192.168.240.128
Completed SYN Stealth Scan at 05:27, 1.11s elapsed (65535 total ports)
Nmap scan report for 192.168.240.128
Host is up, received arp-response (0.00057s latency).
Scanned at 2025-08-27 05:27:39 EDT for 1s
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE REASON
22/tcp open  ssh     syn-ack ttl 64
80/tcp open  http    syn-ack ttl 64
MAC Address: 00:0C:29:5C:1F:0F (VMware)

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 1.34 seconds
           Raw packets sent: 65536 (2.884MB) | Rcvd: 65536 (2.621MB)

     

# Esto lo hace, porque en el anterior comando, tenía un error de ip, y no
# le funcionaba la instrucción...Luego lo corrigió y si le funcionaba el
# comando
$ nmap -p80 --open -T5 -v -n 192.168.240.128
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-27 05:29 EDT
Initiating ARP Ping Scan at 05:29
Scanning 192.168.240.128 [1 port]
Completed ARP Ping Scan at 05:29, 0.07s elapsed (1 total hosts)
Initiating SYN Stealth Scan at 05:29
Scanning 192.168.240.128 [1 port]
Discovered open port 80/tcp on 192.168.240.128
Completed SYN Stealth Scan at 05:29, 0.03s elapsed (1 total ports)
Nmap scan report for 192.168.240.128
Host is up (0.00058s latency).

PORT   STATE SERVICE
80/tcp open  http
MAC Address: 00:0C:29:5C:1F:0F (VMware)

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 0.20 seconds
           Raw packets sent: 2 (72B) | Rcvd: 2 (72B)



$ cat allPorts 
# Nmap 7.95 scan initiated Wed Aug 27 05:27:38 2025 as: /usr/lib/nmap/nmap --privileged -p- --open -sS --min-rate 5000 -vvv -n -Pn -oG allPorts 192.168.240.128
# Ports scanned: TCP(65535;1-65535) UDP(0;) SCTP(0;) PROTOCOLS(0;)
Host: 192.168.240.128 ()        Status: Up
Host: 192.168.240.128 ()        Ports: 22/open/tcp//ssh///, 80/open/tcp//http///        Ignored State: closed (65533)
# Nmap done at Wed Aug 27 05:27:40 2025 -- 1 IP address (1 host up) scanned in 1.34 seconds
 
# Para obtner luego los puertos CTRL + SHIFT + v
$ extractPorts allPorts
───────┬─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
       │ File: extractPorts.tmp
───────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   1   │ 
   2   │ [*] Extracting information...
   3   │ 
   4   │     [*] IP Address: 192.168.240.128
   5   │     [*] Open ports: 22,80
   6   │ 
   7   │ [*] Ports copied to clipboard
   8   │ 
───────┴─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

# CTRL + SHIFT + v 
$ nmap -sCV -p22,80 192.168.240.128 -oN targeted 
Starting Nmap 7.95 ( https://nmap.org ) at 2025-08-27 05:36 EDT
Nmap scan report for 192.168.240.128
Host is up (0.00054s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 57:b1:f5:64:28:98:91:51:6d:70:76:6e:a5:52:43:5d (RSA)
|   256 cc:64:fd:7c:d8:5e:48:8a:28:98:91:b9:e4:1e:6d:a8 (ECDSA)
|_  256 9e:77:08:a4:52:9f:33:8d:96:19:ba:75:71:27:bd:60 (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: DarkHole V2
| http-cookie-flags: 
|   /: 
|     PHPSESSID: 
|_      httponly flag not set
| http-git: 
|   192.168.240.128:80/.git/
|     Git repository found!
|     Repository description: Unnamed repository; edit this file 'description' to name the...
|_    Last commit message: i changed login.php file for more secure 
MAC Address: 00:0C:29:5C:1F:0F (VMware)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 19.78 seconds


$ cat targeted            
# Nmap 7.95 scan initiated Wed Aug 27 05:36:49 2025 as: /usr/lib/nmap/nmap --privileged -sCV -p22,80 -oN targeted 192.168.240.128
Nmap scan report for 192.168.240.128
Host is up (0.00054s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 57:b1:f5:64:28:98:91:51:6d:70:76:6e:a5:52:43:5d (RSA)
|   256 cc:64:fd:7c:d8:5e:48:8a:28:98:91:b9:e4:1e:6d:a8 (ECDSA)
|_  256 9e:77:08:a4:52:9f:33:8d:96:19:ba:75:71:27:bd:60 (ED25519)
80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
|_http-server-header: Apache/2.4.41 (Ubuntu)
|_http-title: DarkHole V2
| http-cookie-flags: 
|   /: 
|     PHPSESSID: 
|_      httponly flag not set
| http-git: 
|   192.168.240.128:80/.git/
|     Git repository found!
|     Repository description: Unnamed repository; edit this file 'description' to name the...
|_    Last commit message: i changed login.php file for more secure 
MAC Address: 00:0C:29:5C:1F:0F (VMware)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Wed Aug 27 05:37:09 2025 -- 1 IP address (1 host up) scanned in 19.78 seconds






( en el puerto 22, copiamos OpenSSH 8.2p1 Ubuntu 4ubuntu0.3 )

Navegador: launchpad OpenSSH 8.2p1 Ubuntu 4ubuntu0.3

( averiguamos que su nombre en clave es: Focal )

( en el puerto 80, copiamos Apache httpd 2.4.41 )

Navegador: launchpad Apache httpd 2.4.41 

( averiguamos que su nombre en clave es: Focal )

Nota: Son iguales, Focal. Si fueran diferentes, tal vez estarían desplegados en contenedores. Que esté desplegado en un Docker, y que lo que comprometamos no sea una máquina real, sino un contenedor. De forma que tendríamos que salir del contenedor, para pivotar a la máquina real.


$ locate http-git.nse
/usr/share/nmap/scripts/http-git.nse



Copia de  http-git: 
|   192.168.240.128:80/.git/
la ip y la pega en el navegador


Navegador: 192.168.240.128
(Ctrl + U)
Aparece: <li><a href="[login.php](http://192.168.240.128/login.php)">Login</a></li>


Se mete dentro, y aparece un formulario.
Navegador: 192.168.240.128/login.php


```



[[02 Explotación, Enumeración]]

