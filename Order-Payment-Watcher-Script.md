```
#! /bin/bash -l

mrl_fn_read=/ttt/yyy/xxxx/xxxx/$(date +'%Y%m')_auth_check.log
# find the max line
mrl_order_mLine=$(cat $mrl_fn_read | wc -l)

# get the history max line
mrl_his_mLine=$(/usr/local/bin/redis-cli get orderlogindex)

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
 recad="ik.nornir@gmail.com"
 echo $name
 # create payload for ssmtp mail
 echo "To: $recad" > $name
 echo "From: mrl-ad@mrliving.com.tw" >> $name
 echo "Subject: MR.LIVING Customer Payment Notified $(date '+%s')" >> $name
 echo "" >> $name


 # find Line x to y
 #test ! -e $(date +'%Y%m')_auth_check.log && exit
 test ! -e $mrl_fn_read && echo "Log file doesn't exist!" && exit
 nl $mrl_fn_read | sed -n "${mrl_z},${mrl_x}p" >> $name

 # exec ssmtp command with tmp txt file we have created
 /usr/sbin/ssmtp $recad < $name

 # set the max line now
 /usr/local/bin/redis-cli set orderlogindex $mrl_x

elif [ $mrl_y -gt $mrl_x ]; then
 /usr/local/bin/redis-cli set orderlogindex 0
else
  echo "Nothing change!"
fi
```