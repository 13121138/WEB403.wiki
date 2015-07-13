//userRegister.jsp

<`%@ page language="java" import="java.util.*" `

`pageEncoding="utf-8" %>`
`<%@ page isELIgnored="false" %>`
`<%`
`String path = request.getContextPath();`
`String basePath = request.getScheme`

`()+"://"+request.getServerName`

`()+":"+request.getServerPort()+path+"/";`
`%>`

`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 `

`Transitional//EN">`
`<html>`
  `<head>`
    `<base href="<%=basePath%>">`
    
    `<title>My JSP 'userRegister.jsp' starting `

`page</title>`
    
	`<meta http-equiv="pragma" content="no-`

`cache">`
	`<meta http-equiv="cache-control" `

`content="no-cache">`
	`<meta http-equiv="expires" content="0">   `

 
	`<meta http-equiv="keywords" `

`content="keyword1,keyword2,keyword3">`
	`<meta http-equiv="description" `

`content="This is my page">`
	
	`<link rel="stylesheet" type="text/css" `

`href="css/font.css">`
	
	`<script type="text/javascript" `

`src="jslib/jquery.js"></script>`
	`<script type="text/javascript" `

`src="jslib/userRegister.js"></script>`
	
	
	
  `</head>`
  
  `<body class=font>`
	`<table width="80%" border="0" `

`align="center" cellpadding="0" cellspacing="0">`
	  `<tr>`
	    `<td align="left">`
	    	`<jsp:include `

`page="homeHead.jsp"></jsp:include>`
	    `</td>`
	  `</tr>`
	  
	  `<tr background="img/117.jpg">`
	    `<td>`
	    `<form `

`action="servlet/UserHandleServlet?type=register" `

`name="form1" method="post">`
		    `<table width="80%" border="0" `

`align="center" cellpadding="0" cellspacing="0">`
		      `<tr>`
		        `<td height="75" `

`colspan="4" align="center"><img src="img/22.png" `

`width="303" height="100"  alt=""/></td>`
		      `</tr>`
		      
		      `<tr>`
		        `<td height="351" `

`colspan="4">`
			        `<table `

`width="60%" border="1" align="center" `

`cellpadding="0" cellspacing="0" style="width: `

`325px; ">`
			          `<tr>`
			            `<td `

`width="46%" height="55" align="right" `

`style="width: 110px; ">用户昵称：</td>`
			            `<td `

`align="center"><input type="text" name="userName" `

`id="userName" onfocus="showUserNameTip()"`
			            		

`onblur="hideUserNameTip();checkUserName`

`();checkinfo()" onchange="checkUserName()" `

`value="${userName}">`
			            `</td>`
			            `<td `

`align="center"><label `

`id="userNameNews"></label></td>`
		         	 `</tr>`
			          `<tr>`
	    				`<td></td>`
	    				

`<td><label id="userNameTip"></label></td>`
	    				`<td></td>`
	    			  `</tr>`
			            
			          `<tr>`
			            `<td `

`height="50" align="right" style="width: 79px; `

`"><p>密码：</p></td>`
			            `<td `

`align="center"><input type="password" `

`name="userPwd" id="userPwd" `

`onfocus="showUserPwdTip()" `

`onblur="hideUserPwdTip();checkpwd1();checkinfo()" `

`value="${userPwd}"></td>`
			            `<td `

`align="center"><label id="userPwdNews" `

`></label></td>`
			           `</tr>`
			           `<tr>`
			            `<td></td>`
			        	`<td  `

`align="right"><label `

`id="userPwdTip"></label></td>`
			          `</tr>`
			          
			          `<tr>`
			            `<td `

`height="44" align="right">确认密码：</td>`
			            `<td `

`align="center"><input type="password" `

`name="pwdConfirm" id="pwdConfirm"  `

`onfocus="showPwdConfirmTip()" onblur="checkpwd2`

`();checkinfo()" value="${pwdConfirm}"></td>`
			            `<td `

`align="center"><label id="pwdConfirmNews" `

`></label></td>`
			          `</tr>`
			         
			           `<tr>`
			            `<td `

`height="50" align="right">电话：</td>`
			            `<td `

`height="50" align="center"><input type="text" `

`name="userPhone" id="userPhone"  `

`onfocus="showPhoneTip()" onblur="checkPhone()" `

`value="${userPhone}"></td>`
			         	`<td `

`align="center"><label id="phoneNews" `

`></label></td>`
			          `</tr>`
			            
			          `<tr>`
			            `<td `

`height="43" align="right">账号：</td>`
			            `<td `

`align="center"><input type="text" `

`name="userAccount" id="userAccount" `

`onfocus="showAccountTip()" `

`onblur="hideAccountTip();checkAccount`

`();checkinfo()" value="${userAccount}"></td>`
			            `<td `

`align="center"><label id="accountNews" `

`></label></td>`
			           `</tr>`
			           `<tr>`
			            `<td></td>`
			        	`<td  `

`align="center"><label id="accountTip">`

`${isRegisterRight}</label></td>`
			          `</tr>`
			        `</table>`
			      `</td>`
		      `</tr>`
		      `<tr>`
		        `<td width="46%" `

`height="51">&nbsp;</td>`
		        `<td width="17%" `

`align="center"><input type="image" `

`name="register" id="register" src="img/6.png" `

`disabled></td>`
		        `<td width="18%" `

`align="center"><img alt="" src="img/13.png" `

`onclick="reset()"></td>`
		        `<td `

`width="19%">&nbsp;</td>`
		      `</tr>`
		    `</table>`
		    `</form>`
		 `</td>`
	  `</tr>`
	  `<tr>`
	    `<td height="56" align="center">`
	   	 `<jsp:include `

`page="tail.jsp"></jsp:include>`
	    `</td>`
	  `</tr>`
	`</table>`
`</body>`
`</html>`

//userLogout.jsp

`<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>`
`<%`
`String path = request.getContextPath();`
`String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";`
`%>`

`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">`
`<html>`
  `<head>`
    `<base href="<%=basePath%>">`
    
    `<title>My JSP 'userLogout.jsp' starting page</title>`
    
	`<meta http-equiv="pragma" content="no-cache">`
	`<meta http-equiv="cache-control" content="no-cache">`
	`<meta http-equiv="expires" content="0">    `
	`<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">`
	`<meta http-equiv="description" content="This is my page">`
	
	`<link rel="stylesheet" type="text/css" href="css/font.css">`
	

  `</head>`
  
  `<body background="img/bg.jpg">`
   `<table width="80%" border="0" align="center" cellpadding="0" cellspacing="0">`
  `<tr>`
    `<td width="100%" height="113" align="center"><img src="img/13.png" width="300" height="77"  alt=""/></td>`
  `</tr>`
  `<tr>`
    `<td height="183"><table width="95%" border="1" align="center" cellpadding="0" cellspacing="0">`
      `<tr align="center">`
        `<td width="14%" height="54">用户Id</td>`
        `<td width="16%">电话</td>`
        `<td width="15%">银行账号</td>`
        `<td width="17%">&nbsp;</td>`
      `</tr>`
      `<tr align="center">`
        `<td height="48">1</td>`
        `<td>18792924553</td>`
        `<td>wuyan</td>`
        `<td><input type="image" name="imageField" id="imageField" src="img/5.png"></td>`
      `</tr>`
    `</table></td>`
  `</tr>`
`</table>`
  `</body>`
`</html>`

//changeUserInfo.jsp

`<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>`
`<%@ page isELIgnored="false" %>`
`<%`
`String path = request.getContextPath();`
`String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";`
`%>`

`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">`
`<html>`
  `<head>`
    `<base href="<%=basePath%>">`
    
    `<title>My JSP 'changeUserInfo.jsp' starting page</title>`
    
	`<meta http-equiv="pragma" content="no-cache">`
	`<meta http-equiv="cache-control" content="no-cache">`
	`<meta http-equiv="expires" content="0">    `
	`<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">`
	`<meta http-equiv="description" content="This is my page">`
	
	`<link rel="stylesheet" type="text/css" href="css/font.css">`
	
	`<script type="text/javascript" src="jslib/jquery.js"></script>`
	`<script type="text/javascript" src="jslib/changeUserInfo.js"></script>`
  `</head>`
  
  `<body background="img/bg.jpg">`
  `<form action="servlet/UserHandleServlet?type=change" name="form1" method="post">`
	`<table width="80%" border="0" align="center" cellpadding="0" cellspacing="0">`
	  `<tr>`
	    `<td height="89" colspan="4" align="center"><img src="img/changeUserInfo.jpg" width="507" height="76"  alt=""/></td>`
	  `</tr>`
	  
	  `<tr>`
	    `<td height="309" colspan="4">`
			    `<table width="100%" border="0" align="center" cellpadding="0" cellspacing="0">`
			      `<tr>`
			        `<td width="75%" height="382" align="right">`
				        `<table width="70%" border="1" align="right" cellpadding="0" cellspacing="0">`
				          `<tr>`
				            `<td height="55" align="right">原始用户昵称：</td>`
				            `<td align="center"><input type="text" name="oldUserName" id="oldUserName" `
				            `onfocus="showOldUserNameTip()" onblur="hideOldUserNameTip();checkOldInfo()" value="${oldUserName}"></td>`
				          `</tr>`
				          `<tr>`
		    				`<td></td>`
		    				`<td><label id="oldUserNameTip"></label></td>`
		    				`<td></td>`
	    			  	  `</tr>`
	    			  	  
				          `<tr>`
				            `<td height="55" align="right">原始用户密码：</td>`
				            `<td align="center"><input type="password" name="oldUserPwd" id="oldUserPwd"`
				            	`onfocus="showOldUserPwdTip()" onblur="hideOldUserPwdTip();checkOldInfo()" value="${oldUserPwd}"></td>`
				          `</tr>`
				           `<tr>`
		    				`<td></td>`
		    				`<td><label id="oldUserPwdTip"></label></td>`
		    				`<td></td>`
	    			  	  `</tr>`
	    			  	  
				          
	    			  	  
				          `<tr>`
				            `<td height="50" align="right"><p>新密码：</p></td>`
				            `<td align="center"><input type="password" name="userPwd" id="userPwd" disabled`
			            		`onfocus="showUserPwdTip()" onblur="hideUserPwdTip();checkpwd1();checkinfo()" value="${userPwd}"></td>`
				          `</tr>`
				           `<tr>`
		    				`<td></td>`
		    				`<td><label id="userPwdTip"></label></td>`
		    				`<td></td>`
	    			  	  `</tr>`
	    			  	  
				          `<tr>`
				            `<td height="47" align="right">确认密码：</td>`
				            `<td height="47" align="center"><input type="password" name="pwdConfirm" id="pwdConfirm" disabled`
			            		`onfocus="showPwdConfirmTip()"  onblur="checkpwd2();checkinfo()" value="${pwdConfirm}"></td>`
				          `</tr>`
				           `<tr>`
		    				`<td></td>`
		    				`<td><label id="pwdConfirmTip"></label></td>`
		    				`<td></td>`
	    			  	  `</tr>`
	    			  	  
				          `<tr>`
				            `<td height="47" align="right">电话：</td>`
				            `<td height="47" align="center"><input type="text" name="userPhone" id="userPhone" disabled`
			            		 `onfocus="showUserPhoneTip()" onblur="checkPhone();checkinfo()" value="${userPhone}"></td>`
				          `</tr>`
				           `<tr>`
		    				`<td></td>`
		    				`<td><label id="userPhone"></label></td>`
		    				`<td></td>`
	    			  	  `</tr>`
	    			  	  
				          `<tr>`
				            `<td height="57" align="right">银行账户Id：</td>`
				            `<td height="57" align="center"><input type="password" name="userAccount" id="userAccount" disabled`
			            		`onfocus="showAccountTip()" onblur="hideAccountTip();checkAccount();checkinfo()" value="${userAccount}"></td>`
				          `</tr>`
				           `<tr>`
		    				`<td></td>`
		    				`<td><label id="accountTip" style="font-size: 20px">${isRegisterRight}</label></td>`
		    				`<td></td>`
	    			  	  `</tr>`
				        `</table>`
				     `</td>`
			        `<td width="25%">`
				        `<table width="87%" border="0" align="left" cellpadding="0" cellspacing="0">`
				          `<tr>`
				            `<td height="48"><label id="oldUserNameNews"></label></td>`
				          `</tr>`
				          `<tr>`
				            `<td height="54"><label id="oldUserPwdNews"></label></td>`
				          `</tr>`
				          `<tr>`
				            `<td height="53"><label id="userNameNews"></label></td>`
				          `</tr>`
				          `<tr>`
				            `<td height="46"><label id="userPwdNews"></label></td>`
				          `</tr>`
				          `<tr>`
				            `<td height="53"><label id="pwdConfirmNews"></label></td>`
				          `</tr>`
				          `<tr>`
				            `<td height="56"><label id="phoneNews"></label></td>`
				          `</tr>`
				          `<tr>`
				            `<td height="53"><label id="accountNews"></label></td>`
				          `</tr>`
				        `</table>`
				     `</td>`
			      `</tr>`
			    `</table>`
			 `</td>`
		  `</tr>`
		  `<tr>`
		    `<td width="24%" height="78">&nbsp;</td>`
		    `<td width="26%" align="center"><input type="image" name="register" id="register" src="img/submitButt.jpg" disabled></td>`
		    `<td width="18%" align="center"><img alt="" src="img/resetButt.jpg" onclick="reset()"></td>`
		    `<td width="25%">&nbsp;</td>`
		  `</tr>`
	`</table>`
	`</form>`
  `</body>`
`</html>`

//userHomepage.jsp

`<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>`
`<%`
`String path = request.getContextPath();`
`String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";`
`%>`

`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">`
`<html>`
  `<head>`
    `<base href="<%=basePath%>">`
    
    `<title>My JSP 'shopHomePage.jsp' starting page</title>`
    
	`<meta http-equiv="pragma" content="no-cache">`
	`<meta http-equiv="cache-control" content="no-cache">`
	`<meta http-equiv="expires" content="0">    `
	`<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">`
	`<meta http-equiv="description" content="This is my page">`
	`<!--`
	`<link rel="stylesheet" type="text/css" href="styles.css">`
	`-->`

  `</head> `

  	 `<frameset rows="25%,75% border="0" frameborder="0">`
		`<frame src="jsp/head.jsp">`
			`<frameset cols="25%,75%" border="0" frameborder="0">`
				`<frame src="jsp/userHomepageLeft.jsp">`
				`<frame src="jsp/userHomepageRight.jsp" name="show">`
			`</frameset>`
		`<frame src="jsp/tail.jsp">`
	`</frameset>`

`</html>`

//userTradeHistory.jsp
`<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>`
`<%`
`String path = request.getContextPath();`
`String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";`
`%>`

`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">`
`<html>`
  `<head>`
    `<base href="<%=basePath%>">`
    
    `<title>My JSP 'userTradeHistory.jsp' starting page</title>`
    
	`<meta http-equiv="pragma" content="no-cache">`
	`<meta http-equiv="cache-control" content="no-cache">`
	`<meta http-equiv="expires" content="0">    `
	`<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">`
	`<meta http-equiv="description" content="This is my page">`
	
	`<link rel="stylesheet" type="text/css" href="css/font.css">`
	

  `</head>`
  
  `<body background="img/bg.jpg">`
    `<table width="80%" border="0" align="center" cellpadding="0" cellspacing="0">`
  `<tr>`
    `<td width="100%" height="113" align="center"><label style="font-size:50px;color:#22c299">用户交易记录</label></td>`
  `</tr>`
  `<tr >`
    `<td height="183"><table width="95%" border="1" align="center" cellpadding="0" cellspacing="0">`
      `<tr align="center">`
        `<td width="14%" height="54">订单号</td>`
        `<td width="16%">商品ID</td>`
        `<td width="15%">店铺ID</td>`
        `<td width="17%">总价</td>`
      `</tr>`
      `<tr align="center">`
        `<td height="48">1</td>`
        `<td>2</td>`
        `<td>burgesst</td>`
        `<td>45</td>`
      `</tr>`
    `</table></td>`
  `</tr>`
`</table>`
  `</body>`
`</html>`






<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%
String path = request.getContextPath();
String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";
%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <base href="<%=basePath%>">
    
    <title>My JSP 'shopHomePage.jsp' starting page</title>
    
	<meta http-equiv="pragma" content="no-cache">
	<meta http-equiv="cache-control" content="no-cache">
	<meta http-equiv="expires" content="0">    
	<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">
	<meta http-equiv="description" content="This is my page">
	<!--
	<link rel="stylesheet" type="text/css" href="styles.css">
	-->

  </head>

  	 <frameset rows="15%,80%,10% border="0" frameborder="0">
		<frame src="jsp/homeHead.jsp">
			<frameset cols="25%,75%" border="0" frameborder="0">
				<frame src="jsp/shopHomepageLeft.jsp">
				<frame src="jsp/shopHomepageRight.jsp" name="show">
			</frameset>
		<frame src="jsp/tail.jsp">
	</frameset>

</html>



<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%
String path = request.getContextPath();
String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";
%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <base href="<%=basePath%>">
    
    <title>My JSP 'shopTradeHistory.jsp' starting page</title>
    
	<meta http-equiv="pragma" content="no-cache">
	<meta http-equiv="cache-control" content="no-cache">
	<meta http-equiv="expires" content="0">    
	<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">
	<meta http-equiv="description" content="This is my page">
	
	<link rel="stylesheet" type="text/css" href="css/font.css">
	

  </head>
  
  <body background="img/bg.jpg">
	<table width="80%" border="0" align="center" cellpadding="0" cellspacing="0">
	  <tr>
	    <td width="100%" height="113" align="center" style="width: 376px; "><img src="img/21.png" width="41" height="41"  alt=""/>&nbsp;&nbsp;&nbsp;&nbsp;<img src="img/21.png" width="41" height="41"  alt=""/></td>
	  </tr>
	  
	  <tr>
	    <td height="208" style="width: 770px; ">
		    <table width="95%" border="1" align="center" cellpadding="0" cellspacing="0">
		      <tr align="center">
		        <td width="14%" height="54">订单号</td>
		        <td width="16%">商品编号</td>
		        <td width="15%">顾客编号</td>
		        <td width="17%">总价</td>
		        </tr>
		      <tr align="center">
		        <td height="48">1</td>
		        <td>2012</td>
		        <td>13121152</td>
		        <td>45</td>
		        </tr>
		    </table>
		</td>
	  </tr>
	</table>
  </body>
</html>



<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%@ page isELIgnored="false" %>
<%
String path = request.getContextPath();
String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";
%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <base href="<%=basePath%>">
    
    <title>My JSP 'changeShopInfo.jsp' starting page</title>
    
	<meta http-equiv="pragma" content="no-cache">
	<meta http-equiv="cache-control" content="no-cache">
	<meta http-equiv="expires" content="0">    
	<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">
	<meta http-equiv="description" content="This is my page">
	
	<link rel="stylesheet" type="text/css" href="css/font.css">
	
	<script type="text/javascript" src="jslib/jquery.js"></script>
	<script type="text/javascript" src="jslib/changeShopInfo.js"></script>
  </head>
  
  <body background="img/bg.jpg">
  <form action="servlet/ShopHandleServlet?type=change" name="form1" method="post">
	<table width="80%" border="0" align="center" cellpadding="0" cellspacing="0">
	  <tr>
	    <td height="113" colspan="4" align="center"><img src="img/changeShopInfo.jpg" width="437" height="72"  alt=""/></td>
	  </tr>
	  
	  <tr>
	    <td height="359" colspan="4">
		    <table width="100%" border="0" align="center" cellpadding="0" cellspacing="0">
		      <tr>
		        <td width="75%" height="371" align="right">
			        <table width="70%" border="1" align="right" cellpadding="0" cellspacing="0">
			          <tr>
			            <td height="55" align="right">原始店铺ID：</td>
			            <td align="center"><input type="text" name="oldShopId" id="oldShopId"
			            	onfocus="showOldShopTip()" onblur="hideOldShopIdTip();;checkOldInfo()"></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="oldShopIdTip"></label></td>
	    				<td></td>
	    			  </tr>
	    			  
			          <tr>
			            <td height="55" align="right">原始店铺密码：</td>
			            <td align="center"><input type="password" name="oldShopPwd" id="oldShopPwd"
			            	onfocus="showOldShopPwdTip()" onblur="hideOldShopPwdTip();checkOldInfo()"></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="oldShopPwdTip"></label></td>
	    				<td></td>
	    			  </tr>
	    			  
			        
	    			  
			          <tr>
			            <td height="50" align="right">店铺名称：</td>
			            <td align="center"><input type="text" name="shopName" id="shopName" disabled
			            	onfocus="showShopNameTip()" onblur="hideShopNameTip();checkShopName();checkinfo()"></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="shopNameTip"></label></td>
	    				<td></td>
	    			  </tr>
	    			  
			          <tr>
			            <td height="50" align="right"><p>密码：</p></td>
			            <td align="center"><input type="password" name="shopPwd" id="shopPwd" disabled
			            	onfocus="showShopPwdTip()" onblur="hideShopPwdTip();checkpwd1();checkinfo()"></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="shopPwdTip"></label></td>
	    				<td></td>
	    			  </tr>
	    			  
			          <tr>
			            <td height="47" align="right">确认密码：</td>
			            <td height="47" align="center"><input type="password" name="pwdConfirm" id="pwdConfirm" disabled
			            	onfocus="showPwdConfirmTip()"  onblur="checkpwd2();checkinfo()"></td>
			            
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="pwdConfirmTip"></label></td>
	    				<td></td>
	    			  </tr>
	    			  
			          <tr>
			            <td height="47" align="right">电话：</td>
			            <td height="47" align="center"><input type="text" name="shopPhone" id="shopPhone" disabled
			            	 onfocus="showPhoneTip()" onblur="checkPhone();checkinfo()"></td>
			           
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="phoneTip"></label></td>
	    				<td></td>
	    			  </tr>
	    			  
			          <tr>
			            <td height="57" align="right">账户Id：</td>
			            <td height="57" align="center"><input type="password" name="shopAccount" id="shopAccount" disabled
			            	onfocus="showAccountTip()" onblur="hideAccountTip();checkAccount();checkinfo()"></td>
			            
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="accountTip">${isRegisterRight}</label></td>
	    				<td></td>
	    			  </tr>
			        </table>
			    </td>
		        <td width="25%">
			        <table width="87%" border="0" align="left" cellpadding="0" cellspacing="0">
			          <tr>
			            <td height="63"><label id="oldShopIdNews"></label></td>
			          </tr>
			          <tr>
			            <td height="54"><label id="oldShopPwdNews"></label></td>
			          </tr>
			          <tr>
			            <td height="50"><label id="shopIdNews"></label></td>
			          </tr>
			          <tr>
			            <td height="43"><label id="shopNameNews"></label></td>
			          </tr>
			          <tr>
			            <td height="46"><label id="shopPwdNews"></label></td>
			          </tr>
			          <tr>
			            <td height="48"><label id="pwdConfirmNews"></label></td>
			          </tr>
			          <tr>
			            <td height="56"><label id="phoneNews"></label></td>
			          </tr>
			          <tr>
			            <td height="53"><label id="accountNews"></label></td>
			          </tr>
			        </table>
			     </td>
		      </tr>
		    </table>
		 </td>
	  </tr>
	  <tr>
	    <td width="23%" height="90">&nbsp;</td>
	    <td width="27%" align="center"><input type="image" name="register" id="register" src="img/submitButt.jpg" disabled></td>
	    <td width="18%" align="center"><img alt="" src="img/resetButt.jpg" onclick="reset()"></td>
	    <td width="24%">&nbsp;</td>
	  </tr>
	</table>
	</form>
  </body>
</html>




<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%@ page isELIgnored="false" %>
<%
String path = request.getContextPath();
String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";
%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <base href="<%=basePath%>">
    
    <title>My JSP 'shopRegister.jsp' starting page</title>
    
	<meta http-equiv="pragma" content="no-cache">
	<meta http-equiv="cache-control" content="no-cache">
	<meta http-equiv="expires" content="0">    
	<meta http-equiv="keywords" content="keyword1,keyword2,keyword3">
	<meta http-equiv="description" content="This is my page">

	<link rel="stylesheet" type="text/css" href="css/font.css">
	
	<script type="text/javascript" src="jslib/jquery.js"></script>
	<script type="text/javascript" src="jslib/shopRegister.js">
	</script>

  </head>
  
  <body>
	<table width="80%" border="0" align="center" cellpadding="0" cellspacing="0" class="font">
	  <tr>
	    <td align="left">
	    	<jsp:include page="homeHead.jsp"></jsp:include>
	    </td>
	  </tr>
	  
	  <tr background="img/bg.jpg">
	    <td>
	     <form action="servlet/ShopHandleServlet?type=register" name="form1" method="post">
		    <table width="80%" border="0" align="center" cellpadding="0" cellspacing="0">
		      <tr>
		        <td height="117" colspan="4" align="center"><img src="img/shopRegister.jpg" width="358" height="70"  alt=""/></td>
		      </tr>
		      
		      <tr>
		        <td height="324" colspan="4">
		         
			        <table width="60%" border="1" align="center" cellpadding="0" cellspacing="0">
			          <tr>
			            <td width="46%" height="50" align="right">店铺ID：</td>
			            <td height="50" align="center"><input type="text" name="shopId" id="shopId"
			            	onfocus="showShopIdTip()" onblur="hideUserIdTip();checkShopId();checkinfo()" value="${shopId}"></td>
			            <td align="center"><label id="shopIdNews" style="font-size: 40px"></label></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="shopIdTip"></label></td>
	    				<td></td>
	    			  </tr>
			          
			          <tr>
			            <td height="50" align="right">店铺名称：</td>
			            <td height="50" align="center"><input type="text" name="shopName" id="shopName"
			            	onfocus="showShopNameTip()" onblur="hideShopNameTip();checkShopName();checkinfo()" value="${shopName}"></td>
			             <td align="center"><label id="shopNameNews"></label></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="shopNameTip"></label></td>
	    				<td></td>
	    			  </tr>
			          
			          <tr>
			            <td height="50" align="right"><p>密码：</p></td>
			            <td height="50" align="center"><input type="password" name="shopPwd" id="shopPwd"
			            	onfocus="showShopPwdTip()" onblur="hideShopPwdTip();checkpwd1();checkinfo()" value="${shopPwd}"></td>
			            <td align="center"><label id="shopPwdNews"></label></td>
			          </tr>
			           <tr>
	    				<td></td>
	    				<td><label id="shopPwdTip"></label></td>
	    				<td></td>
	    			  </tr>
			          
			          <tr>
			            <td height="50" align="right">确认密码：</td>
			            <td height="50" align="center"><input type="password" name="pwdConfirm" id="pwdConfirm"
			            	onfocus="showPwdConfirmTip()"  onblur="checkpwd2();checkinfo()" value="${pwdConfirm}"></td>
			         	<td align="center"><label id="pwdConfirmNews"></label></td>
			          </tr>
			          
			          
			          <tr>
			            <td height="50" align="right">电话：</td>
			            <td height="50" align="center"><input type="text" name="shopPhone" id="shopPhone"
			            	onfocus="showPhoneTip()" onblur="checkPhone();checkinfo()" value="${shopPhone}"></td>
			          	<td align="center"><label id="phoneNews"></label></td>
			          </tr>
			          
			          <tr>
			            <td height="50" align="right">账户Id：</td>
			            <td height="50" align="center"><input type="text" name="shopAccount" id="shopAccount"
			            	onfocus="showAccountTip()" onblur="hideAccountTip();checkAccount();checkinfo()" value="${shopAccount}"></td>
			          	<td align="center"><label id="accountNews"></label></td>
			          </tr>
			          <tr>
	    				<td></td>
	    				<td><label id="accountTip" style="font-size: 20px">${isRegisterRight}</label></td>
	    				<td></td>
	    			  </tr>
			        </table>
			        
			     </td>
		      </tr>
		      <tr>
		        <td width="46%" height="129">&nbsp;</td>
		        <td width="17%" align="center"><input type="image" name="register" id="register" src="img/submitButt.jpg" disabled></td>
		        <td width="18%" align="center"><img alt="" src="img/resetButt.jpg" onclick="reset()"></td>
		        <td width="19%">&nbsp;</td>
		      </tr>
		    </table>
		    </form>
		  </td>
	  </tr>
	  <tr>
	    <td height="56" align="center">
	    	<jsp:include page="tail.jsp"></jsp:include>
	    </td>
	  </tr>
	</table>
  </body>
</html>