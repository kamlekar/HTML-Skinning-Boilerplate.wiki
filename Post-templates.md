Post templates concept is necessary when the information, to show inside a template, is at Server side. These type of templates require compiling on runtime using JavaScript. 

### For example:

In a project, when a user logs in, he/she must be greeted with simple message like:

    Hello {{ user_name }}!

So, JavaScript sends a request to access the username and then Server will respond with username which must be replaced in `user_name` variable. To compile this HTML template on runtime, we need to include the template plugin (_which in this case is `nunjucks`, but you can modify the boilerplate easily to include your favorite template engine_)