**AIX size on blocks**

find . -size +1024 -xdev -exec ls -l {} \;



**Remove errot_\*log logs**

find . -name "errpt_*log" -exec rm {} \;



**Find a word on files** 

find .v/ -type f -print | xargs grep -i "find_word"

grep -ir find_word /path/a/b



find /tmp/tmp_email_* -mtime +60 |xargs rm

find /tmp/tmp_email_* -mtime +2 -exec rm {} \;





find . -mtime -1 -exec mv ‘{}’ new_dir \;

find /var/dataflux/log -mtime -1 -exec cp -p ‘{}’ ~501924789/Log_IM141302 \;



find . -mmin +60 -mmin -180 -exec cp '{}' new_dir \;



Busca y muesta los archivos en los que encontro lo que estabamos buscando

find . -type f | xargs grep -l ERROR

find . -type f | xargs egrep -i ERROR

o

find . | xargs grep -l ERROR 

Muestra la line a y el archivo

nohup find . ! -newer AFO_AccountingPostProcessor_11-21-2013.err -exec gzip {} \; &



find . ! -newer  file.old -exec gzip {} \;





list files with a date less to one year



find . -type f -mtime -365 -exec ls -l '{}' \;



send files to DEV NULL join with the files in the subfolders



find . -type f -exec cp /dev/null {} \;



Listar archivos



find . -type f -exec ls -l {} \;







Find





el problema es que algunos archivos los identifica como texto

# find ./ -type f -print | xargs grep "loquebusco" > /tmp/results.txt





find /tmp/tmp_email_* -mtime +60 |xargs rm

find messages.* -mtime +2 -exec rm {} \;





find . -mtime -1 -exec mv ‘{}’ new_dir \;

find /var/dataflux/log -mtime -1 -exec cp -p ‘{}’ ~501924789/Log_IM141302 \;



find . -mmin +60 -mmin -180 -exec cp '{}' new_dir \;



Busca y muesta los archivos en los que encontro lo que estabamos buscando

find . -type f | xargs grep -l ERROR

find . -type f | xargs egrep -i ERROR

o

find . | xargs grep -l ERROR 

Muestra la line a y el archivo

nohup find . ! -newer AFO_AccountingPostProcessor_11-21-2013.err -exec gzip {} \; &



find . ! -newer  -exec gzip {} \;





list files with a date less to one year



find . -type f -mtime -365 -exec ls -l '{}' \;





send files to DEV NULL join with the files in the subfolders



find . -type f -exec cp /dev/null {} \;



Listar archivos



find . -type f -exec ls -l {} \;



OR

find /etc -name vfstab -o -name profile



AND

find . ! -name "backup_etc*" -a ! -name "." -a ! -name "tar_etc.tar" -exec rm -r {} \;