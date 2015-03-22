
光看程序是很难有长进的，所以，必须自己多编写程序

宇宙黑洞之后的微博  发布于2015年3月22日 13:14  .



就是下面这点程序，都让我出了三个错误，第一个错误在preg_replace()函数上少了一个参量，第二个错误是打错了一个字，第三个错误是没有采用@。这个符号是让函数的报错不能显示出来，第四个错误忘记放一点文字在echo命令中，因为返回值false,true是不会显示的。
<?php
function TestWrite($d)
{
	
	$d=preg_replace("#\/$#","",$d);
	if($fp=@fopen($d."/"."_dedefile.txt","w"))
	{
		fclose($fp);
		if(@unlink($fp)) return true;
		else return false;
	}
return false;
}
echo "error".TestWrite("ggg")."<br>";
echo "ok".TestWrite(dirname(__FILE__)."/include");