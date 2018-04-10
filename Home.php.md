
<!DOCTYPE html>
<!--[if lt IE 7]>      <html class="no-js lt-ie9 lt-ie8 lt-ie7"> <![endif]-->
<!--[if IE 7]>         <html class="no-js lt-ie9 lt-ie8"> <![endif]-->
<!--[if IE 8]>         <html class="no-js lt-ie9"> <![endif]-->
<!--[if gt IE 8]><!--> 
<?php
$page = array_key_exists("p", $_REQUEST) ?  $_REQUEST["p"] : "home";
$page = !!preg_match('/^(home|room|rates|winery|contacts|where-we-are)$/i',$page) ? $page : "home";
$room="";
if ($page=="room"){
	$room= array_key_exists("r", $_REQUEST) ?  $_REQUEST["r"] : "";
}
function url_origin( $s, $use_forwarded_host = false )
{
    $ssl      = ( ! empty( $s['HTTPS'] ) && $s['HTTPS'] == 'on' );
    $sp       = strtolower( $s['SERVER_PROTOCOL'] );
    $protocol = substr( $sp, 0, strpos( $sp, '/' ) ) . ( ( $ssl ) ? 's' : '' );
    $port     = $s['SERVER_PORT'];
    $port     = ( ( ! $ssl && $port=='80' ) || ( $ssl && $port=='443' ) ) ? '' : ':'.$port;
    $host     = ( $use_forwarded_host && isset( $s['HTTP_X_FORWARDED_HOST'] ) ) ? $s['HTTP_X_FORWARDED_HOST'] : ( isset( $s['HTTP_HOST'] ) ? $s['HTTP_HOST'] : null );
    $host     = isset( $host ) ? $host : $s['SERVER_NAME'] . $port;
    return $protocol . '://' . $host;
}

function full_url( $s, $use_forwarded_host = false )
{
    return url_origin( $s, $use_forwarded_host ) . $s['REQUEST_URI'];
}
function getCurrentUrlInLang($lang='it')
{
$currentUrl= $_SERVER['REQUEST_URI'];
$newUrl="/$lang/".substr($currentUrl, 4);
return $newUrl;	
}
$absolute_url = full_url( $_SERVER );
//$currentUrl=
?>
<html class="no-js"> <!--<![endif]-->
    <head>
    	
        <title><?=$page?>Podere Arundineto</title>
		<meta name="viewport" content="width=device-width,user-scalable=no, initial-scale=1.0,minimum-scale=1.0, maximum-scale=1.0">
        <meta charset="utf-8">
         <meta name="author" content="www.poderearundineto.it"  />
        <meta name="Description" content="<?=$curMsgs["$page"]["head"]["meta"]["description"]?>" />
        <meta name="KEYWORDS" content="<?=$curMsgs["$page"]["head"]["meta"]["keywords"]?>" />
        <meta name="language" content="<?=$lang?>"  />
        <meta name="distribution" content="global"  />
        <meta name="audience" content="all"  />
        <meta name="author-mail" content="info@poderearundineto.it" />
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <link href="/css/flexslider.min.css" rel="stylesheet" type="text/css" media="all"/>
        <link href="/css/line-icons.min.css" rel="stylesheet" type="text/css" media="all"/>
        <link href="/css/elegant-icons.min.css" rel="stylesheet" type="text/css" media="all"/>
        <link href="/css/lightbox.min.css" rel="stylesheet" type="text/css" media="all"/>
        <link href="/css/bootstrap.min.css" rel="stylesheet" type="text/css" media="all"/>
        <link href="/css/theme-1.css" rel="stylesheet" type="text/css" media="all"/>
        <link href="/css/custom.css" rel="stylesheet" type="text/css" media="all"/>
        <!--[if gte IE 9]>
        	<link rel="stylesheet" type="text/css" href="/css/ie9.css" />
		<![endif]-->
        <link href='http://fonts.googleapis.com/css?family=Open+Sans:300italic,400italic,400,300,600,700%7CRaleway:700' rel='stylesheet' type='text/css'>
        <script src="/js/modernizr-2.6.2-respond-1.1.0.min.js"></script>
        <link href="http://fonts.googleapis.com/css?family=Cardo:400,400italic" rel="stylesheet" type="text/css">
        <link href="/css/font-cardo.css" rel="stylesheet" type="text/css">
		<link rel="stylesheet" href='/css/slideshow.css' type="text/css" />
		<link rel="stylesheet" href='/css/slideshow2.css' type="text/css" />
		<script type="text/javascript" src="/js/xfade2.js"></script>
		<link href="/css/Stili.css" rel="stylesheet" type="text/css" />
		<link rel="stylesheet" type="text/css" href="/css/style1.css">
        <link href="/css/arundineto.css" rel="stylesheet" type="text/css" media="all"/>
        <script type="text/javascript" src="/build/demo.js"></script>
        <script>
		  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
		  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
		  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
		  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');
		
		  ga('create', 'UA-102230573-1', 'auto');
		  ga('send', 'pageview');
		
		</script>
		<style>
		</style>
        <?php
        include("include/head.php")
        ?>
    </head>

    <body>


        <?php 
            include("include/header.php")
        ?>
		
        <?php 
            include("include/body.php")
        ?>
        	
            <div class="col-xs-12 col-sm-12 col-md-12 col-lg-12 text-center" style="padding-bottom:5px">	
                
            </div> 
            <div class="col-sm-12 text-center" style="padding-bottom:20px">	
                <font style="color:#231F20">© 2017</font></span>
            </div>
       	
				
		<script src="https://www.youtube.com/iframe_api"></script>
		<script src="/js/jquery.min.js"></script>
        <script src="/js/jquery.plugin.min.js"></script>
        <script src="/js/bootstrap.min.js"></script>
        <script src="/js/jquery.flexslider-min.js"></script>
        <script src="/js/smooth-scroll.min.js"></script>
        <script src="/js/skrollr.min.js"></script>
        <script src="/js/spectragram.min.js"></script>
        <script src="/js/scrollReveal.min.js"></script>
        <script src="/js/isotope.min.js"></script>
        <script src="/js/twitterFetcher_v10_min.js"></script>
        <script src="/js/lightbox.min.js"></script>
        <script src="/js/jquery.countdown.min.js"></script>
        <script src="/js/scripts.js"></script>
        <link rel="stylesheet" type="text/css" href="http://cdnjs.cloudflare.com/ajax/libs/cookieconsent2/3.0.1/cookieconsent.min.css" />
        <script src="http://cdnjs.cloudflare.com/ajax/libs/cookieconsent2/3.0.1/cookieconsent.min.js"></script>
        <script>window.cookieconsent.initialise({"palette":{"popup":{"background":"#efefef","text":"#404040"},"button":{"background":"#8ec760","text":"#ffffff"}}});</script>
    </body>
</html>
		