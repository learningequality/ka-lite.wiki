![](https://photos-2.dropbox.com/t/1/AADGWRnYauSXnWWCxHrmJxB_6c0cFneOFaoil1NcmocLvg/12/165210948/png/1024x768/3/1417410000/0/2/ka-lite-django-architecture.png/OQd5lNEBSP8wlMf4mMovqjO6fl_QYsk8lXCdbJHeMaU)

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