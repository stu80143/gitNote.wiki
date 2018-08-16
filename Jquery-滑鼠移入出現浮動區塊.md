<!DOCTYPE HTML>
<html>
<head>
<meta http-equiv="Content-Type" Content="text/html; charset=utf-8" />
<script type="text/javascript" src="http://code.jquery.com/jquery-1.9.1.js"></script>

<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" crossorigin="anonymous"></script>

<title>javascript</title>

</head>

<body>
    <div class="col"><p></p></div>
    <div class="col">
        <button type="button" class="btn btn-primary">區塊一</button>
        <button type="button" class="btn btn-primary">區塊二</button>
        <button type="button" class="btn btn-primary">區塊三</button>
        <button type="button" class="btn btn-primary">區塊四</button>
        <button type="button" class="btn btn-primary">區塊五</button>
        <button type="button" class="btn btn-primary">區塊六</button>
    </div>
    <div class="col"> <hr> </div>
    <div class="col overlay" style="display:none;">
        <button type="button" class="btn btn-dark">子區塊一</button>
        <button type="button" class="btn btn-dark">子區塊二</button>
        <button type="button" class="btn btn-dark">子區塊三</button>
        <button type="button" class="btn btn-dark">子區塊四</button>
        <button type="button" class="btn btn-dark">子區塊五</button>
        <button type="button" class="btn btn-dark">子區塊六</button>
    </div>
    <div class="col overlay" style="display:none;">
        <button type="button" class="btn btn-secondary">子區塊一</button>
        <button type="button" class="btn btn-secondary">子區塊二</button>
        <button type="button" class="btn btn-secondary">子區塊三</button>
        <button type="button" class="btn btn-secondary">子區塊四</button>
        <button type="button" class="btn btn-secondary">子區塊五</button>
        <button type="button" class="btn btn-secondary">子區塊六</button>
    </div>
    <div class="col overlay" style="display:none;">
        <button type="button" class="btn btn-success">子區塊一</button>
        <button type="button" class="btn btn-success">子區塊二</button>
        <button type="button" class="btn btn-success">子區塊三</button>
        <button type="button" class="btn btn-success">子區塊四</button>
        <button type="button" class="btn btn-success">子區塊五</button>
        <button type="button" class="btn btn-success">子區塊六</button>
    </div>
    <div class="col overlay" style="display:none;">
        <button type="button" class="btn btn-danger">子區塊一</button>
        <button type="button" class="btn btn-danger">子區塊二</button>
        <button type="button" class="btn btn-danger">子區塊三</button>
        <button type="button" class="btn btn-danger">子區塊四</button>
        <button type="button" class="btn btn-danger">子區塊五</button>
        <button type="button" class="btn btn-danger">子區塊六</button>
    </div>
    <div class="col overlay" style="display:none;">
        <button type="button" class="btn btn-warning">子區塊一</button>
        <button type="button" class="btn btn-warning">子區塊二</button>
        <button type="button" class="btn btn-warning">子區塊三</button>
        <button type="button" class="btn btn-warning">子區塊四</button>
        <button type="button" class="btn btn-warning">子區塊五</button>
        <button type="button" class="btn btn-warning">子區塊六</button>
    </div>
    <div class="col overlay" style="display:none;">
        <button type="button" class="btn btn-info">子區塊一</button>
        <button type="button" class="btn btn-info">子區塊二</button>
        <button type="button" class="btn btn-info">子區塊三</button>
        <button type="button" class="btn btn-info">子區塊四</button>
        <button type="button" class="btn btn-info">子區塊五</button>
        <button type="button" class="btn btn-info">子區塊六</button>
    </div>

</body>
    <script type="text/javascript">
    $('div.overlay').each(function(index,obj){
        $(obj).attr("id","oid"+index);
        $(obj).attr("parent","bid"+index);
    });

    $('button.btn-primary').each(function(index,obj){
        $(obj).attr("id","bid"+index);
        $(obj).attr("childer","oid"+index);
    });

    $("button.btn-primary").hover(function(){
        $("div.overlay").hide();
        var index = $(this).index();
        $(this).attr("status","1");
        $("#oid"+index).show();
    },function(){
        var _this = this;
        $(this).attr("status","0");
        setTimeout(function(){
            if($(_this).attr("status") != "1"){
                $("#"+$(_this).attr("childer")).hide();
            }
        },1000);

    });

    $("div.overlay").hover(function(){
        $("#"+$(this).attr("parent")).attr("status","1");
    },function(){
        $("#"+$(this).attr("parent")).attr("status","0");
        var _this = this;
        setTimeout(function(){
            if($("#"+$(_this).attr("parent")).attr("status") != "1"){
                $(_this).hide();
            }
        },1000);
    });
  </script>
  <script type="text/javascript" src="https://ecvip.pchome.com.tw/ecapi/all/traceapi/v1/index.php/prod?offset=1&_callback=aa&_=1532577461472"></script>
</body>
</html>
