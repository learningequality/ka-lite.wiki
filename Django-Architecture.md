![ka-lite-django-architecture](https://cloud.githubusercontent.com/assets/8663934/5520481/9abac9cc-89bd-11e4-9a16-b144177306a6.png)

**References**
* [The Django Request-Response Cycle](http://irisbeta.com/article/245366784/the-django-request-response-cycle/)
* [Django Request-Response Image](http://irisoccipital.s3.amazonaws.com/media/1048576/0174cf4a743911e4b422025f83075d2c.jpg)

* Request
	* Client
		* Django Templates
		* Javascript / CoffeeScript
		* Handlebars
		* Backbone JS
		* CSS/LESS
		* TODO(@AmodiaRichard): Bootstrap

	* Web Server
		* WSGI
		* Request (middleware / tastypie)
		* URLS (tastypie)
		* View (middleware)

* Response
	* Web Server
		* WSGI
		* Response (middleware / tastypie)