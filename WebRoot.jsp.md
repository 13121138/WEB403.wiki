`<%@ page language="java" import="java.util.*" pageEncoding="utf-8"%>
<%
String path = request.getContextPath();
String basePath = request.getScheme()+"://"+request.getServerName()+":"+request.getServerPort()+path+"/";
%>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html>
  <head>
    <base href="<%=basePath%>">
    
    <title>My JSP 'userTradeHistory.jsp' starting page</title>
    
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
    <td width="100%" height="113" align="center"><label style="font-size:50px;color:#22c299">用户交易记录</label></td>
  </tr>
  <tr >
    <td height="183"><table width="95%" border="1" align="center" cellpadding="0" cellspacing="0">
      <tr align="center">
        <td width="14%" height="54">订单号</td>
        <td width="16%">商品ID</td>
        <td width="15%">店铺ID</td>
        <td width="17%">总价</td>
      </tr>
      <tr align="center">
        <td height="48">1</td>
        <td>2</td>
        <td>burgesst</td>
        <td>45</td>
      </tr>
    </table></td>
  </tr>
</table>
  </body>
</html>

<shopHomePage />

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


