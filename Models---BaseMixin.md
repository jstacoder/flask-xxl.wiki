## Models

To use the `BaseMixin` class, please define `DATABASE_URI` in your settings, ie:

```python
DATABASE_URI = 'sqlite:///xxx.db'
```

For easy model creation, we have a class we can inherit many useful methods, `flask_xxl.basemodels.BaseMixin`. This class has a number of goodies:

+ attrs
 - session
 - engine
 - metadata
 - query

+ methods
  - save
  - delete
  - get
  - get_all

also defines your models `__tablename__` and `id` column