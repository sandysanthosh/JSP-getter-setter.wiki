Welcome to the JSP-getter-setter wiki!

### -->param:
one.jsp:
`name=request.getParameter("name");`
`password=request.getParameter("password");`

### two.jsp:
`param:<jsp:param name="name" value="santhosh">`
`param:<jsp:param name="password" value="password">`

### -->include action:

copy result:

include directive:

copy from one page to another


`<jsp:forward>=getReqestDispatcher().forward()`

--->### jsp:forward:

source and destination.

direct commnunication

### sendRedirect:

indirect source and destination.


<jsp:useBean>

* id
* class
* scope
* ->page
* ->request
* ->session
* ->application
* type
* beanName

java name:

* String name;
* String password;
* getter()
* setter()

### user bean:

<jsp:useBean id="name" class="com.psedoms.model.name" scope="request"/>

### set property:
`<jsp:useBean id="useBean" class="com.test.class" scoper="request"/>`
`<jsp:setProperty name="" property="propertyname|*" value="..." param="..."/>`

`</jsp:useBean>`



### name.jsp:

`<form name="f1" action="setName.jsp">`
`<p>First Name:<input type="text" name="firstname" id="firstname"/></p>`
`<p>Last Name:<input type="text" name="lastname" id="lastname"/></p>`
`<p><input type="submit" value="submit"/></p>`
`</form>`

### setName.jsp:

`<jsp:useBean id="nameBean" class="com.psdemos.model.name" scoper="request"/>`
`<jsp:setProperty name="nameBean" property="firstname" param="firstname"/>`
`<jsp:setProperty name="nameBean" property="lastname" param="lastname"/>`
`<jsp:setProperty name="nameBean" property="*"/>`
`</jsp:useBean>`

### getProperty:

`<jsp:useBean id="nameBean" class="com.psdemos.model.Name" scope="session">`
`<p>First name:<jsp:getProperty name="nameBean" property="firstname"></p>`
`<p>First name:<jsp:getProperty name="nameBean" property="firstname"></p>`
`</jsp:useBean>`






