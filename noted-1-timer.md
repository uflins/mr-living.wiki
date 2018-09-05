 ```
<span style="font-size: large;"><a id="hhn"> 0 </a> 小時 / <a id="mmn"> 0 </a> 分 / <a id="ssn"> 0 </a> 秒 </span>
<p style="font-size: large;">&nbsp;</p>
<p style="font-size: small;text-align: left;">優惠活動訊息不漏接!</p>
<script type="text/javascript">
var DifferenceHour = -1;
var DifferenceMinute = -1;
var DifferenceSecond = -1;
var Tday = new Date("Sep 5, 2018 11:59:59") ;
var daysms = 24 * 60 * 60 * 1000;
var hoursms = 60 * 60 * 1000;
var Secondms = 60 * 1000;
var microsecond = 1000;

function mclock(){
 var time = new Date();
var hour = time.getHours();
var minute = time.getMinutes();
var second = time.getSeconds();
var timevalue = ""+((hour > 12) ? hour-12:hour);
timevalue +=((minute < 10) ? ":0":":")+minute;
timevalue +=((second < 10) ? ":0":":")+second;
timevalue +=((hour >12 ) ? " PM":" AM");
var convertHour = DifferenceHour;
var convertMinute = DifferenceMinute;
var convertSecond = DifferenceSecond;
var Diffms = Tday.getTime() - time.getTime();
DifferenceHour = Math.floor(Diffms / daysms);
Diffms -= DifferenceHour * daysms;
DifferenceMinute = Math.floor(Diffms / hoursms);
Diffms -= DifferenceMinute * hoursms;
DifferenceSecond = Math.floor(Diffms / Secondms);
Diffms -= DifferenceSecond * Secondms;
var dSecs = Math.floor(Diffms / microsecond);

if(convertMinute != DifferenceMinute) document.getElementById("hhn").innerHTML=DifferenceMinute;
if(convertSecond != DifferenceSecond) document.getElementById("mmn").innerHTML=DifferenceSecond;
document.getElementById("ssn").innerHTML=dSecs;
}

setInterval("mclock()",1000);

</script>
```