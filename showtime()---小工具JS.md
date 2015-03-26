<html>
<head>
</head>
<body>
<div name="test" id="lb_current"></div> 
<script language="javascript" type="text/javascript">

    function ShowTime()
    {
        var lb_current = document.getElementById('lb_current');
        var cur = new Date();

        if(navigator.appName.indexOf("Explorer") >-1)
        {

                lb_current.innerText = cur.getFullYear();
                var month2 = cur.getMonth();
                lb_current.innerText = lb_current.innerText + "-" + (month2<9 ? "0": "" )+ (month2+1) ;
                
                var date2 = cur.getDate();
                lb_current.innerText = lb_current.innerText + "-" + (date2<10 ? "0": "" ) +cur.getDate();
                
                var hours2 = cur.getHours();
                lb_current.innerText= lb_current.innerText + " " + (hours2<10 ? "0": "" ) +cur.getHours();
                
                var minutes2 = cur.getMinutes();
                lb_current.innerText= lb_current.innerText+":"+ (minutes2<10 ? "0": "" ) +cur.getMinutes();
                
                var seconds2 = cur.getSeconds();
                lb_current.innerText= lb_current.innerText+":"+ (seconds2<10 ? "0": "" ) +cur.getSeconds();
        }
        else
        {
                lb_current.textContent = cur.getFullYear();
                var month2 = cur.getMonth();
                lb_current.textContent = lb_current.textContent + "-" + (month2<9 ? "0": "" )+ (month2+1) ;
                
                var date2 = cur.getDate();
                lb_current.textContent = lb_current.textContent + "-" + (date2<10 ? "0": "" ) +cur.getDate();
                
                var hours2 = cur.getHours();
                lb_current.textContent= lb_current.textContent + " " + (hours2<10 ? "0": "" ) +cur.getHours();
                
                var minutes2 = cur.getMinutes();
                lb_current.textContent= lb_current.textContent+":"+ (minutes2<10 ? "0": "" ) +cur.getMinutes();
                
                var seconds2 = cur.getSeconds();
                lb_current.textContent= lb_current.textContent+":"+ (seconds2<10 ? "0": "" ) +cur.getSeconds();
        }

        setTimeout(ShowTime, 1000);
    
    }
    ShowTime();
       
  </script>
</body>
</html>