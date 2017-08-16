Welcome to the whollytape wiki!

tape commands

```
lsscsi

lsscsi -g generic names

root@nas:~# lsscsi -g
[0:0:32:0]   enclosu DP       BACKPLANE        1.07  -          /dev/sg0 
[0:2:0:0]    disk    DELL     PERC H700        2.10  /dev/sda   /dev/sg1 
[0:2:1:0]    disk    DELL     PERC H700        2.10  /dev/sdb   /dev/sg2 
[1:0:0:0]    tape    IBM      ULT3580-TD3      73P5  /dev/st0   /dev/sg4 
[1:0:0:1]    mediumx IBM      3573-TL          3.90  /dev/sch0  /dev/sg5 
[2:0:0:0]    cd/dvd  PLDS     DVD-ROM DS-8D3SH HD51  /dev/sr0   /dev/sg3 
[4:0:0:0]    tape    IBM      ULT3580-TD3      73P5  /dev/st1   /dev/sg6

mtx -f /dev/sg5 status

root@nas:~# mtx -f /dev/sg5 status
  Storage Changer /dev/sg5:2 Drives, 47 Slots ( 3 Import/Export )
Data Transfer Element 0:Full (Storage Element 15 Loaded):VolumeTag = djhsjkgjk                        
Data Transfer Element 1:Empty
      Storage Element 1:Full :VolumeTag=000blblhlkljh   
............                     
      Storage Element 15:Empty   
............                  
      Storage Element 44:Empty
      Storage Element 45 IMPORT/EXPORT:Full :VolumeTag=lkjnmjbmnbmnbnm                    
      Storage Element 46 IMPORT/EXPORT:Empty
      Storage Element 47 IMPORT/EXPORT:Empty

```
