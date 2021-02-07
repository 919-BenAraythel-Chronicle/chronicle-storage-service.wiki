What is H2 Console?  
H2 Console is a GUI to interact with the H2 internal instance.  

Configurations  

Inside SecurityConfig.java, inside the method configure():   

Make the following changes:   
From:  
```
.antMatchers("/*")
                        .authenticated()
```
To:  
```
.antMatchers("/*")
                        .permitAll()
```
Also add the following before the method closes:  

`http.headers().frameOptions().disable();`

----------------------------------------------------------------------   

Inside application.properties, add the following above `spring.datasource.url`:  

`spring.h2.console.enabled=true`
----------------------------------------------------------------------  

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////  

Access H2-console:  

Open http://localhost:8080/myapp/h2-console:  
You can find the url, username, password inside application.properties, they are labeled as spring.datasource….  
NOTE: “” doesn’t mean empty string, it means you have to literally type “”  
Click connect and now you have access to the database  
