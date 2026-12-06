Modularity: I applied dependency inversion. ProductService depends on the ProductRepository interface rather than on InMemoryProductRepository. Storage is separated from business rules.

Testability: I can now create ProductService in a test with new ProductSevice. Any ProductRepository can be provided to ProductService. This was not possible in tutorial 6. 

The swap test: If i moved ta a database, a new class implementing ProductRepository can be added. The exception handler, ProductController.jave and ProductService.java might not change at all.