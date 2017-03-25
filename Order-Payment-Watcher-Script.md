```
#!/bin/bash

mrl_fn_read=$(date +'%Y%m')_#SetYoursHere.log
# find the max line
mrl_order_mLine=$(cat $mrl_fn_read | wc -l)

# get the history max line
mrl_his_mLine=$(redis-cli get orderlogindex)

mrl_x=$(($mrl_order_mLine))
mrl_y=$((mrl_his_mLine))
mrl_z=$((mrl_his_mLine+1))
echo 'Max LN Now'
echo $mrl_x
echo 'Max LN History'
echo $mrl_y

# if new line or not
if [ $mrl_x -gt $mrl_y ]; then
 echo "${mrl_z},${mrl_x}p"
 name=/tmp/$(date '+%s')_ssmtp_mail.txt
 recad="#SetYoursHere@gmail.com"
 echo $name
 # create payload for ssmtp mail
 echo "To: $recad" > $name
 echo "From: #SetYoursHere@mrliving.com.tw" >> $name
 echo "Subject: MR.LIVING Customer Payment Notified $(date '+%s')" >> $name
 echo "" >> $name


 # find Line x to y
 test ! -e $mrl_fn_read && exit
 nl $mrl_fn_read | sed -n "${mrl_z},${mrl_x}p" >> $name

 # exec ssmtp command with tmp txt file we have created
 ssmtp $recad < $name

 # set the max line now
 redis-cli set orderlogindex $mrl_x

else
  echo "Nothing change!"
fi
```