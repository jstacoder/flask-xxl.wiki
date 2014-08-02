Welcome to the flask-xxl wiki!

## Flask-XXL

here the goal is to make flask almost as easy to use as
django. With django style __url routing__, and __template filter registration__
in the settings file, along with url modules, context_processor registration and
app(blueprint) registration, just add in settings file like djangos INSTALLED_APPS

```python
INSTALLED_BLUEPRINTS = [
    # use your project blueprints
    'bp_name.bp_name',
    # or installed by pip
    'package.bp_name.bp_name',
    # or just use the built in apps
    'flask.ext.xxl.apps.auth.auth',
    'flask.ext.xxl.apps.admin.admin',
    'flask.ext.xxl.apps.page.page',
```