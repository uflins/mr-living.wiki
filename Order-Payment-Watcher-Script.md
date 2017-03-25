```
#!/bin/bash

# find the max line
mrl_order_mLine=$(cat 201703_auth_check.log | wc -l)

# get the history max line
mrl_his_mLine=$(redis-cli get orderlogindex)

mrl_x=$(($mrl_order_mLine+1))
mrl_y=$((mrl_his_mLine+1))
echo 'Max LN Now'
echo $mrl_x
echo 'Max LN History'
echo $mrl_y

# if new line or not
if [ $mrl_x -gt $mrl_y ]; then
 echo "${mrl_y},${mrl_x}p"
 name=/tmp/$(date '+%s')_ssmtp_mail.txt
 recad="#SET your EMAIL@gmail.com" 
 echo $name
 # create payload for ssmtp mail
 echo "To: $recad" > $name
 echo "From: #SET your EMAIL@mrliving.com.tw" >> $name  
 echo "Subject: MR.LIVING Customer Payment Notified $(date '+%s')" >> $name
 echo "" >> $name


 # find Line x to y
 nl 201703_xxxx.log | sed -n "${mrl_y},${mrl_x}p" >> $name

 # exec ssmtp command with tmp txt file we have created
 ssmtp $recad < $name

 # set the max line now
 redis-cli set orderlogindex $mrl_x

else
  echo "Nothing change!"
fi
```