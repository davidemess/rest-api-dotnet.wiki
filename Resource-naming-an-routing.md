### HTTP Verbs are meaningful
* POST: Create
* GET: Retrieve
* PUT: Complete update of the resource
* PATCH: Partial update of the resource
* DELETE: Delete

***

### Corret routing examples
* GET /movies
<BR> (is important to use plural names)
* GET /movies/1
* GET /movies/1/ratings
* GET /ratings/me 
<BR> (for your own rating)

If you want to rate a movie:

Bad: 
* GET /moviews/1/rate

Do not use verbs on routing, the http request verb will explain what you are doing.

Good:
* PUT /movies/1/ratings
* POST /movies/1/ratings


