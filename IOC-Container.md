@Component  -> Create beans of it.

Any IOC Container should be able to do the following things

 - Find Beans

 - Wire Dependencies

 - Manage Lifecycle of the bean

Application Context -> Bean factory + AOP + Internalization + web Application Context 


Bean Factory  -> Basic IOC container -> Should be used only when we are in severe memory constraints else go for Application Context.


Application Context declaration

@Configuration
class SpringContext{}

Application Context ctx = new AnnotationConfigApplicationContext(SpringContext.class)

