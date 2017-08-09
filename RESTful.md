# Integration testing for REST api layer

Lately I have been writing REST layer for our existing services, as we are slowly migrating from flex-based UI to AngularJS.
>I would like to share my experience while writing integration test cases for this rest apis.

Spring gives us out of the shelves excellent apis to write integration test suite for rest services, but I was more interested on how internally it works, so decided to work with core level apis like json-path/json-smart jars.

>First you need to import below dependencies in your project

- dependency org="com.jayway.jsonpath" name="json-path" rev="1.1.0"
- dependency org="com.jayway.jsonpath" name="json-path-assert" rev="1.1.0" 
- dependency org="net.minidev" name="json-smart" rev="2.0-RC3"

Supposed you have below service in your project - EmployeeRestController.java

	@RestController
	public class Employee {

		@Autowired
		@Qualifier("newEmployee")
		private transient Employee employeeService;
	   
		@RequestMapping(value = "employees", method = RequestMethod.GET)
		public Collection<Employee> getEmployees() {
			return this.employeeService.getEmployees();
		}

		@RequestMapping(value = "employees/{employeeId}", method = RequestMethod.PUT)
		public Employee updateEmployee(@PathVariable final long employeeId,	@RequestBody final Employee Employee) {
			return this.employeeService.updateEmployee(Employee, Employee);
		}
	}


We would be using the MockMvc class that works as main entry point for the server-side Spring MVC test support.

It needs setting up so we put that in our @Before setUp() method.

		@Before
		public void setUp() {
			LOGGER.info("Setting up test...");
			mockMvc = MockMvcBuilders.webAppContextSetup(wac).build();
		}

So before actually testing and calling our apis, first we need to confirm that our servletcontext is loaded successfully, so for that it is good practice to have below one test cases for every rest controller class.

            @Test
		public void givenWac_whenServletContext_thenItProvidesRestController() {
			ServletContext servletContext = wac.getServletContext();

			Assert.assertNotNull(servletContext);
			Assert.assertTrue(servletContext instanceof MockServletContext);
			Assert.assertNotNull(wac.getBean("workflowRest"));
		}
    

Now we would need to call the actual service api with the help of mockMVC instance that we created previously.

		@Test
		public void testGetEmployees() throws Exception {
			Long stepId = step1.getId();
			mockMvc.perform(get("/employees")).andExpect(status().isOk())
					.andDo(new ResultHandler() {

						@Override
						public void handle(MvcResult result) throws Exception {
							String json = result.getResponse().getContentAsString();
							LOGGER.info("Returned JSON: " + json);

						}
					}).andExpect(content().contentType(contentType))
					.andExpect(jsonPath("$[0].id", is(STAFF_ID.intValue())))
					.andExpect(jsonPath("$[0].staffId", is(STAFF_ID.intValue())))
					.andExpect(jsonPath("$[0].active", is(true)))
					.andExpect(jsonPath("$[0].defaultProfile", is(true)));

		}

Pretty compact code huh !
Basically it looks like because of static imports, let go through important ones, one by one.

			import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
			import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.put;
			import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
			import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
			import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;


MockMvcRequestBuilders.get(urlTemplate, urlVariable)
> Create a MockHttpServletRequestBuilder for a GET request.

MockMvcRequestBuilders.put(urlTemplate, urlVariables)
> Create a MockHttpServletRequestBuilder for a PUT request.

MockMvc.perform(requestBuilder)
> This expect a request builder that we get from get and put of MockMvcRequestBuilders class. It returns ResultActions object that we can run ResultMatchers against. 

For eg.jsonPath that returns ResultMatcher from MockMvcResultMatchers class as mentioned in below snippet.

			public static JsonPathResultMatchers jsonPath(String expression, Object ... args) {
					return new JsonPathResultMatchers(expression, args);
			}     
