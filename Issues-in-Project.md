Problem-1
**java error:-  dynamic web module require java 1.6 or newer**
solution:-
http://qussay.com/2013/09/13/solving-dynamic-web-module-3-0-requires-java-1-6-or-newer-in-maven-projects/

Problem-2
**tomcat error:-  Could not publish server configuration for Tomcat v8.0 Server at localhost.**
solution:-
http://stackoverflow.com/questions/7239613/multiple-contexts-with-the-same-path-error-running-web-service-in-eclipse-using

problem-3
**dispatcher servlet error:- Multiple annotations found at this line:**
 - cvc-complex-type.2.4.c: The matching wildcard is strict, but no declaration can be found for element 'mvc:annotation-driven'.
 - schema_reference.4: Failed to read schema document 'http://www.springframework.org/schema/mvc/spring-mvc.xsd', because 1) could not find the 
  document; 2) the document could not be read; 3) the root element of the document is not <xsd:schema>.
solution:-
select --------------cut the statement --------clean project -----------------paste the statement       error is remove (It’s a internal error in dispatcher -servlet)

pronlem-4
**H2 console error:-Sorry, remote connections ('webAllowOthers') are disabled on this server. **
solution:-
wireless IP already using by other user(confict showing)

problem-5
**security error:-Spring Security is not working**
solution:-
I have not added filter & filter-mapping on web .xml                                                                                                                                                                                                                                                            <!-- Spring Security -->
        <filter>
            <filter-name>springSecurityFilterChain</filter-name>
            <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
        </filter>

        <filter-mapping>
            <filter-name>springSecurityFilterChain</filter-name>
            <url-pattern>/*</url-pattern>
        </filter-mapping>

problem:-6
**domain class:- Long (capital L of long belongs to class)**
solution:-
we use smalll (l) of long datatype

problem:-7
secuity:-when I am click on manage_categories,suppliers,products it is not redirect to jsp .it redirect to login page .(due to logical error in implementing security).
solution:-
/ is missing after ** in intercept url pattern                                                                                                                                                                                                                (url:-http://stackoverflow.com/questions/24948651/spring-security-difference-between-and-url-pattern-in-spring-security)

problem:-8
security:-HTTP Status 404 - /Sparescart/j_spring_security_check
solution:-
this tag is missing in spring security  (login-processing-url="/j_spring_security_check")                                                                                                                                                                                              link:-http://stackoverflow.com/questions/31606057/j-spring-security-check-http-status-404-custom-login