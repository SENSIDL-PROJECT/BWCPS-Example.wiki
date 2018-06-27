# Tutorial
- Declarative Services, see [[1]](http://blog.vogella.com/2016/06/21/getting-started-with-osgi-declarative-services/) and [[2]](http://www.vogella.com/tutorials/OSGiServices/article.html#the-osgi-declarative-services-functionality)

# Annotations
No need for an  OSGI component description. BndTools generates them using OSGi annotations. You can check it in `generated/name-of-bundle.jar/OSGI-INF/`.

```
@Component(service = IPublisher.class) --> provide interface

@Reference --> reference method (set/unset)

@Activator --> activator method
```