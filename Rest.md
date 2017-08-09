# Integration testing for layer

Lately I have been writing REST layer for our existing services, as we are slowly migrating from flex-based UI to AngularJS.
>I would like to share my experience while writing integration test cases for this rest apis.

Spring gives us out of the shelves excellent apis to write integration test suite for rest services, but I was more interested on how internally it works, so decided to work with core level apis like json-path/json-smart jars.

>First you need to import below dependencies in your project

- dependency org="com.jayway.jsonpath" name="json-path" rev="1.1.0"
- dependency org="com.jayway.jsonpath" name="json-path-assert" rev="1.1.0" 
- dependency org="net.minidev" name="json-smart" rev="2.0-RC3"

Supposed you have below service in your project - EmployeeRestController.java

`@RestController`
`public class Employee {`
    `@Autowired`
    `@Qualifier("newEmployee")`
    `private transient Employee employeeService;`
   
    `@RequestMapping(value = "employees", method = RequestMethod.GET)`
    `public Collection<Employee> getEmployees() {`
        `return this.employeeService.getEmployees();`
    `}`

    `@RequestMapping(value = "employees/{employeeId}", method = RequestMethod.PUT)`
    `public Employee updateEmployee(@PathVariable final long employeeId,`
            `@RequestBody final Employee Employee) {`
        `return this.employeeService.updateEmployee(Employee, Employee);`
    `}`
`}`



